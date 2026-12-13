# Questions de compréhension

Réponses aux questions du TP, à partir du déploiement du wiki (Wiki.js + PostgreSQL) avec Helm et Argo CD sur les environnements `wiki-staging` et `wiki-prod`.

---

## 1. Pourquoi PostgreSQL est-il un StatefulSet et Wiki.js un Deployment ?

Parce qu'on a besoin que la base de données garde une **identité unique et stable** sur le cluster, alors qu'un Deployment crée des pods avec des noms différents et interchangeables.

Concrètement, un StatefulSet apporte trois garanties dont une base de données a besoin :

| Garantie | StatefulSet (PostgreSQL) | Deployment (Wiki.js) |
| --- | --- | --- |
| Nom du pod | Stable : `wiki-prod-postgresql-0`, même après redémarrage | Aléatoire : `wiki-prod-wiki-plateform-5f55bcc5c8-jmg9q` |
| Stockage | **Un PVC propre à chaque pod**, créé par `volumeClaimTemplates` et rattaché au même pod à chaque redémarrage | Pas de volume propre ; les pods sont interchangeables |
| Démarrage et arrêt | Ordonnés, un pod après l'autre | En parallèle, par rolling update |

La différence de fond est la notion d'**état**. PostgreSQL **est** l'état de l'application : ses fichiers de données doivent rester attachés au même pod, et un seul processus doit écrire dedans. Wiki.js, lui, est **sans état** : tout ce qu'il connaît est stocké dans la base. N'importe quel pod wiki peut répondre à n'importe quelle requête, on peut donc en lancer deux (`replicas: 2`), les remplacer et les mettre à jour progressivement sans rien perdre.

---

## 2. À quoi servent les vagues de synchronisation ici ? Que se passerait-il sans elles ?

Les vagues de synchronisation (`argocd.argoproj.io/sync-wave`) servent à **décider l'ordre de déploiement** et à bien **gérer les dépendances** entre les objets. Argo CD applique une vague, **attend qu'elle soit saine** (`Healthy`), puis passe à la suivante.

Dans notre chart :

| Vague | Objets | Pourquoi à ce moment |
| --- | --- | --- |
| `-1` | SealedSecret → Secret `wiki-db` | La base et le wiki en ont besoin pour démarrer |
| `0` | PostgreSQL (StatefulSet, Service) | Le wiki a besoin de la base |
| `1` | Wiki.js (Deployment, Service, Ingress) | La base est prête |
| `2` | PVC et CronJob de sauvegarde | Rien ne dépend d'eux |

**Sans les vagues**, Argo CD appliquerait tout en même temps :
- les pods de PostgreSQL et du wiki démarreraient avant que le Secret existe, et resteraient en `Error` ;
- le wiki démarrerait avant la base : l'init container `wait-for-db` attendrait, ou, sans lui, Wiki.js planterait en boucle (`CrashLoopBackOff`) ;
- Argo CD afficherait une application `Degraded` ou `Progressing` pendant plusieurs minutes, avec des erreurs et des redémarrages dans les logs.

Kubernetes finirait généralement par converger tout seul, mais de façon désordonnée et difficile à diagnostiquer. Les vagues rendent le déploiement **prévisible**.


---

## 3. Pourquoi la prod est-elle en synchronisation manuelle ? Un argument pour `selfHeal` en prod, et un contre.

La prod est en synchronisation manuelle pour que **chaque changement soit validé avant d'être appliqué** par une personne compétente : elle relit le diff dans la console, puis clique sur **Sync**, pendant la fenêtre de déploiement autorisée (lundi–vendredi, 9h–17h). Un commit poussé par erreur ne part donc pas directement en prod.

`selfHeal` ne fonctionne qu'avec la synchronisation automatique : il annule toute différence entre le cluster et Git.

**Pour `selfHeal` en prod** : la prod correspond **toujours** à ce qui a été relu et validé dans Git. Une modification manuelle oubliée (un `kubectl scale`, un `kubectl edit` pendant un incident) est annulée automatiquement, au lieu de rester en place sans trace. C'est aussi une protection contre les modifications non autorisées.

**Contre `selfHeal` en prod** :
- pendant un incident, une action d'urgence faite à la main (réduire des replicas, désactiver une fonctionnalité) serait **annulée en quelques secondes**, au pire moment ;
- et surtout, `selfHeal` impose la synchronisation automatique : **chaque commit poussé serait appliqué en prod sans validation humaine**. On perdrait le contrôle qui justifie la synchronisation manuelle, comme on l'a vu en S2 avec le tag `2.5-hotfix` qui aurait directement atteint la prod.

---

## 4. Quelle est la différence entre le rollback de la console Argo CD et un `git revert` ? Lequel utiliser en staging, et pourquoi ?

Le **rollback de la console** Argo CD redéploie une révision précédente tirée de l'historique d'Argo CD, **sans toucher à Git**. Il est **temporaire**, car la seule source de vérité est Git dans l'approche GitOps : l'application devient `OutOfSync`, et au prochain sync on retrouve la version de Git, donc l'erreur.

Le **`git revert`** crée un **nouveau commit** qui annule le commit fautif. Le retour à la version précédente est **permanent**, car c'est Git lui-même qui est corrigé. Il garde aussi la trace de l'incident et de sa correction dans l'historique, et peut être relu comme n'importe quel commit.


**En staging, on utilise `git revert`.** Le staging est en synchronisation automatique avec `selfHeal` : Argo CD **refuse** le rollback de la console tant que la sync automatique est active, et même s'il l'acceptait, il réappliquerait la version de Git quelques secondes plus tard. Le rollback de la console n'a de sens qu'en prod, en sync manuelle, comme mesure d'urgence en attendant la correction dans Git.

---

## 5. Le Secret `wiki-db` n'est pas dans Git. Deux inconvénients, et deux solutions utilisées en entreprise.

**Inconvénients :**
- **Il faut le recréer à la main à chaque fois** : la reconstruction n'est pas automatique. 
- **Il est difficile à stocker et à suivre** : pas d'historique des changements, pas de trace de qui l'a modifié, et des valeurs qui peuvent diverger entre environnements. Le mot de passe circule aussi en clair, dans l'historique du shell ou par messagerie.

On ne peut pas simplement le mettre dans Git : un Secret Kubernetes n'est qu'**encodé en base64**, pas chiffré, et n'importe qui ayant accès au dépôt pourrait le décoder.

**Solutions utilisées en entreprise :**
- **Sealed Secrets** : le Secret est chiffré avec la clé publique d'un contrôleur installé dans le cluster. Le SealedSecret chiffré peut aller dans Git, et seul le contrôleur, avec sa clé privée, sait le déchiffrer. C'est la solution mise en place dans le TP.
- **Un coffre-fort de secrets comme HashiCorp Vault** (ou AWS Secrets Manager, Azure Key Vault…), relié au cluster par l'**External Secrets Operator**. Git ne contient qu'une référence au secret (« le mot de passe se trouve à tel chemin dans Vault »), et l'opérateur crée le Secret Kubernetes à partir du coffre. Les secrets sont centralisés, audités, et peuvent changer automatiquement.



---

## 6. Pourquoi `helm list -n wiki-prod` ne montre-t-il rien alors que tout est déployé avec un chart Helm ?

Parce qu'Argo CD **n'exécute pas `helm install`**. Il utilise Helm uniquement pour le **templating** : il génère les manifestes avec l'équivalent de `helm template`, avec les bonnes valeurs, puis applique lui-même chaque objet au cluster.

Or `helm list` ne regarde pas les objets déployés. Il lit les **enregistrements de release** que `helm install` et `helm upgrade` créent dans le namespace.


---

## 7. Que protège exactement l'AppProject ? Démonstration en déployant dans `default` avec le projet `wiki`.

L'AppProject définit **ce que les Applications du projet ont le droit de faire**. C'est une barrière de sécurité : même si quelqu'un écrit une Application, elle ne peut pas sortir de ce cadre.

| Règle de notre AppProject `wiki` | Ce qu'elle protège |
| --- | --- |
| `sourceRepos` | Seul le dépôt `DeudjuiMarcel/wiki-js` peut être déployé : pas de code venu d'un autre dépôt |
| `destinations` | Seuls les namespaces `wiki-staging` et `wiki-prod` sont autorisés : impossible de déployer dans `default`, `kube-system` ou `argocd` |
| `clusterResourceWhitelist` | Seule la ressource de niveau cluster `Namespace` est autorisée : pas de ClusterRole, de CRD… |
| `syncWindows` | La prod ne se synchronise que du lundi au vendredi, de 9h à 17h |
| `roles` | Le rôle `doc-team` voit les deux applications mais ne peut synchroniser que le staging |

### Démonstration

On crée une Application qui utilise le projet `wiki` mais vise le namespace `default`.

**`test-default.yaml`**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-default
  namespace: argocd
spec:
  project: wiki
  source:
    repoURL: https://github.com/DeudjuiMarcel/wiki-js
    targetRevision: main
    path: charts/wiki-plateform
    helm:
      valueFiles:
        - values.yaml
        - values-staging.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: default
```

```bash
kubectl apply -f test-default.yaml
argocd app get test-default
kubectl get application test-default -n argocd \
  -o jsonpath='{.status.conditions[*].message}{"\n"}'
```

**Résultat** : l'Application est créée, mais en **`InvalidSpecError`**, avec un message indiquant que la destination (`https://kubernetes.default.svc`, namespace `default`) ne correspond à aucune destination autorisée dans le projet `wiki`. Son statut est `Unknown`, et **aucune ressource n'est créée** dans `default`.
![Test default project](img/test-default.png)

Nettoyage :
```bash
kubectl delete application test-default -n argocd
```

---

## 8. La sauvegarde est sur un PVC du même cluster. Pourquoi est-ce insuffisant en production réelle ? Que proposer ?

Parce que si le cluster tombe, **on perd tout**, les données **et** leurs sauvegardes. Une sauvegarde stockée au même endroit que ce qu'elle protège ne survit pas à sa destruction. Plusieurs incidents suffisent :
- **la perte du namespace** : on l'a vu en S5, le PVC de sauvegarde a disparu avec `wiki-staging` ;
- **la perte du nœud** : avec `local-path`, le PVC est un simple dossier sur le disque du worker ; si ce disque lâche, la base et sa sauvegarde partent ensemble, même si le cluster tourne encore ;
- **la perte du cluster entier**, une erreur d'administration ou une attaque (rançongiciel) qui touche tout ce qui est accessible depuis le cluster.

Il faut donc au moins une sauvegarde **externe**, une sur un **support non connecté**, et une autre sur un **support différent**. C'est la règle **3-2-1** :
- **3** copies des données ;
- sur **2** supports différents ;
- dont **1** hors site, et idéalement une copie hors ligne ou immuable, qu'une attaque ne peut pas effacer.

**Proposition concrète :**
1. Le CronJob envoie chaque `pg_dump` vers un **stockage objet hors du cluster**
2. Les sauvegardes sont **horodatées**, **chiffrées**, et une **politique de rétention** les garde, par exemple, 7 jours, 4 semaines et 12 mois.
3. Une copie régulière est faite sur un **support déconnecté** du réseau.
4. La **restauration est testée régulièrement**, comme dans le scénario S4 : une sauvegarde n'est validée qu'une fois restaurée avec succès.
