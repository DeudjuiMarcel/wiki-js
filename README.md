# Lot 5 : Scénarios d'exploitation

Ce document explique, étape par étape, les cinq scénarios d'exploitation du wiki déployé avec Helm et Argo CD : ce qu'on fait, les commandes, ce qu'on doit observer et pourquoi.

**Contexte du cluster**

| Élément | Valeur |
| --- | --- |
| Environnements | `wiki-staging` (sync automatique, `selfHeal`) et `wiki-prod` (sync manuelle) |
| Chart | `charts/wiki-plateform`, avec le sous-chart `postgresql` |
| Déploiement | Argo CD, via un ApplicationSet qui génère `wiki-staging` et `wiki-prod` |
| CNI | Calico |
| Stockage | StorageClass `local-path`, `RECLAIMPOLICY: Delete`, `WaitForFirstConsumer` |

**Une règle générale pour tous les scénarios** : Git est la source de vérité. Toute correction durable passe par un commit et un push. Une modification faite directement dans le cluster est soit annulée (staging, `selfHeal`), soit signalée comme un écart (prod).

---

## S1 · Évolution et promotion staging → prod

**Tâche** : isoler la base avec une NetworkPolicy, d'abord en staging, puis en prod après relecture du diff. Le chart passe en 0.2.0.

### Le principe

Par défaut, tous les pods du cluster peuvent se joindre. La NetworkPolicy dit : *seuls les pods portant le label `db-access: "true"` peuvent joindre PostgreSQL sur le port 5432*.

```yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-network-policy
spec:
  podSelector:              # les pods PROTÉGÉS : la base
    matchLabels:
      app.kubernetes.io/name: postgresql
      app.kubernetes.io/instance: {{ .Release.Name }}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:      # les pods AUTORISÉS
            matchLabels:
              db-access: "true"
      ports:
        - protocol: TCP
          port: 5432
{{- end }}
```

Points d'attention :
- `"true"` **entre guillemets** : sans guillemets, YAML lit un booléen et l'API refuse l'objet (il reste `Missing` dans Argo CD).
- Tous les pods qui parlent à la base ont besoin du label : le wiki, mais aussi les pods de **sauvegarde** et de **restauration**.
- Sans `namespaceSelector`, l'autorisation ne vaut que dans le même namespace : le wiki du staging ne peut pas joindre la base de prod.

### Étapes

1. Garder `networkPolicy.enabled: false` dans `values.yaml`, et mettre `true` dans **`values-staging.yaml`** uniquement.
2. Passer `version: 0.2.0` dans `Chart.yaml`.
3. Faire valider le rendu par le cluster, sans rien créer :
   ```bash
   helm template wiki-staging charts/wiki-plateform \
     -f charts/wiki-plateform/values.yaml \
     -f charts/wiki-plateform/values-staging.yaml \
     | kubectl apply --dry-run=server -n wiki-staging -f -
   ```
4. Pousser :
   ```bash
   git add . && git commit -m "Chart 0.2.0 : Activation du NetworkPolicy Postgresql (staging)" && git push
   ```
5. Le staging se synchronise tout seul : la NetworkPolicy apparaît dans l'arbre d'Argo CD.

![La prise en compte de l'objet networkPolicy](img/argonetpol.png)

### Vérifier

| Test | Commande | Résultat attendu |
| --- | --- | --- |
| Le wiki fonctionne | Ouvrir l'URL du staging | La page s'affiche |
| Un pod quelconque est bloqué | voir ci-dessous (`intrus`) | `no response` après 5 s |
| Un pod autorisé passe | voir ci-dessous (`autorise`) | `accepting connections` |

```bash
# Sans le label : doit échouer
kubectl run intrus --rm -it --restart=Never -n wiki-staging \
  --image=postgres:16-alpine -- \
  pg_isready -h wiki-staging-postgresql -p 5432 -t 5

# Avec le label : doit réussir
kubectl run autorise --rm -it --restart=Never -n wiki-staging \
  --labels="db-access=true" \
  --image=postgres:16-alpine -- \
  pg_isready -h wiki-staging-postgresql -p 5432 -t 5
```

![Test de networkPolicy](img/testnetworkpolicy.png)

Le second test est indispensable : il prouve que c'est **la règle** qui filtre, et pas une panne réseau quelconque. Un trafic bloqué par une NetworkPolicy n'est pas refusé, il est ignoré : la connexion attend jusqu'au délai maximal.

### Le point CNI

Kubernetes **stocke** une NetworkPolicy dans tous les cas, mais c'est le **CNI** qui l'applique.

| CNI | NetworkPolicy |
| --- | --- |
| Calico, Cilium, Weave, Antrea | Appliquées |
| Flannel seul | Acceptées sans erreur, **sans aucun effet** |

Notre cluster utilise **Calico** : les pods portent les annotations `cni.projectcalico.org/podIP` et leurs IP sont en `192.168.0.0/16`. Pour le confirmer :
```bash
kubectl get pods -A | grep -Ei "calico|flannel|cilium"
```
Avec Flannel seul, le test `intrus` aurait répondu `accepting connections`.

### Promotion en prod

1. Mettre `networkPolicy.enabled: true` dans `values-prod.yaml`, pousser.
2. La prod est en sync manuelle : Argo CD la marque **OutOfSync**, sans rien appliquer.
3. Relire le diff : bouton **App Diff**, ou `argocd app diff wiki-prod`. On doit y voir :
   - l'ajout de la NetworkPolicy ;
   - le label `helm.sh/chart` qui passe à `wiki-plateform-0.2.0` sur tous les objets du chart.
4. **Sync** (pendant la fenêtre de déploiement : lundi–vendredi, 9h–17h).
5. Rejouer les deux tests avec `-n wiki-prod` et `-h wiki-prod-postgresql`.

---

## S2 · Mauvaise version poussée en staging

**Situation** : un collègue pousse `image.tag: "2.5-hotfix"`, un tag qui n'existe pas.

### Simuler l'incident

```yaml
# values-staging.yaml
image:
  repository: ghcr.io/requarks/wiki
  pullPolicy: IfNotPresent
  tag: "2.5-hotfix"
```
```bash
git add . && git commit -m "changement du tag par un collegue simulation" && git push
```

### Ce qu'on observe

| Où | État |
| --- | --- |
| Argo CD, Sync | **Synced** : le cluster correspond bien à Git |
| Argo CD, Health | **Progressing**, puis **Degraded** après 10 min (`progressDeadlineSeconds`) |
| Nouveau ReplicaSet | Son pod est en `ErrImagePull` puis `ImagePullBackOff` |
| Anciens pods | Toujours `Running` |
| Site | **Toujours accessible** |

![Statut de notre application sur argo cd](img/s2ImageError.png)

Deux enseignements :
- **Synced ne veut pas dire que tout fonctionne** : Argo CD a fidèlement déployé une erreur.
- **Le rolling update protège le service** : Kubernetes ne supprime les anciens pods qu'au fur et à mesure que les nouveaux deviennent prêts. Aucun nouveau pod ne démarre, donc les anciens restent.

Pour voir la cause : cliquer sur le pod dans Argo CD (onglet **Events**), ou
```bash
kubectl describe pod <pod-en-erreur> -n wiki-staging | tail -10
```

### Corriger proprement : `git revert`

L'erreur est arrivée par Git, elle se corrige par Git.
```bash
git log --oneline -- charts/wiki-plateform/values-staging.yaml   # retrouver le commit fautif
git revert --no-edit <id-du-commit>
git push
```
![Commande pour restaurer l'état de notre application suite au imagepullbackoff](img/s2command.png)

`git revert` crée un **nouveau commit** qui annule exactement le commit fautif. L'historique garde la trace de l'incident et de sa correction.

Vérifier le retour à la normale :
```bash
kubectl rollout status deployment/wiki-staging-wiki-plateform -n wiki-staging
```

![Etat restauré de notre application suite à la correction du imagepullbackoff](img/s2backoverview.png)

> À faire : `img/s2backoverview.png` est la capture de l'état Healthy après correction, à ajouter dans le dossier `img/` (le LaTeX d'origine réutilisait `s2command.png` à cet endroit).

### Ce qu'il ne faut pas faire

| Option | Pourquoi l'éviter |
| --- | --- |
| `git reset --hard` + `git push --force` | Réécrit un historique partagé, efface la trace de l'incident |
| `kubectl edit` / `kubectl set image` | Annulé aussitôt par `selfHeal` : Git contient toujours le mauvais tag |
| Rollback depuis Argo CD | Refusé en sync automatique, et Git garde l'erreur |

Modifier le fichier à la main serait acceptable pour corriger **vers une nouvelle valeur** (un vrai tag de correctif). Pour revenir à l'état précédent, le revert est plus sûr.

---

## S3 · Modification manuelle en prod (drift)

**Situation** : pendant un incident, quelqu'un lance
```bash
kubectl -n wiki-prod scale deploy wiki-prod-wiki-plateform --replicas=1
```

### Comment Argo CD le signale

- L'application passe en **OutOfSync** : c'est un **drift**, le cluster s'écarte de Git.
- Elle reste **Healthy** : un pod fonctionne, il n'y a pas de panne.

![Prise en compte du scaledown via la commande kubectl](img/s3scaledwn.png)

- Le **Diff** (bouton dans la console, ou `argocd app diff wiki-prod`) montre `replicas: 2` dans Git contre `replicas: 1` dans le cluster.

En prod, pas de `selfHeal` : Argo CD **signale** mais **ne corrige pas**.

### Ce qu'on fait

| Cas | Action |
| --- | --- |
| La réduction était temporaire, pour l'incident | Une fois l'incident terminé, **Sync** pour revenir à l'état de Git (dans la fenêtre de déploiement) |
| La nouvelle valeur doit rester | La reporter dans `values-prod.yaml` et pousser : le changement est tracé, relu, et l'appli redevient Synced |

Dans les deux cas, on ne laisse pas un drift durable.

### Comparaison avec le staging

| | Staging | Prod |
| --- | --- | --- |
| Sync | Automatique + `selfHeal` | Manuelle |
| Effet du `kubectl scale` | Annulé en quelques secondes | Reste en place |
| Signalement | Bref OutOfSync, puis Synced | OutOfSync jusqu'à décision humaine |

En staging, le nombre de replicas est déjà de 1 : la commande ne change rien. Pour voir la correction automatique, tester avec `--replicas=3` : un troisième pod apparaît puis est supprimé presque immédiatement.

---

## S4 · Sauvegarde et restauration

**Situation** : déclencher une sauvegarde tout de suite, vérifier le fichier, supprimer la page « Procédure VPN » en prod et la restaurer.

### Le principe

Ni la sauvegarde ni la restauration ne lisent le PVC de la base. Elles passent **par le réseau** :

```
Pod de sauvegarde / restauration   (label db-access: "true")
  ├── monte le PVC de sauvegarde          → écrit ou lit le fichier .tar
  └── se connecte à wiki-prod-postgresql:5432 → pg_dump / pg_restore
```

### 1. Déclencher une sauvegarde

```bash
kubectl -n wiki-prod create job --from=cronjob/wiki-backup-job manual-job
kubectl logs job/manual-job -n wiki-prod
```

Pièges rencontrés :
- **Mot de passe manquant** : injecter `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, et `PGPASSWORD` depuis le Secret `wiki-db`.
- **Volume `emptyDir`** : un volume déclaré sans type devient un dossier temporaire, effacé avec le pod. Le Job affiche `Complete` mais la sauvegarde est perdue. Il faut un `persistentVolumeClaim` avec `claimName`. (`volumeClaimTemplates` n'existe que pour les StatefulSets.)
- **Job à relancer** : son template est figé, il faut le supprimer avant de le recréer (`kubectl delete job manual-job -n wiki-prod`).

### 2. Vérifier le fichier

```bash
kubectl run lister --rm -it --restart=Never -n wiki-prod --image=busybox:1.36 \
  --labels="db-access=true" \
  --overrides='{"spec":{"containers":[{"name":"lister","image":"busybox:1.36","command":["ls","-lh","/backup"],"volumeMounts":[{"name":"b","mountPath":"/backup"}]}],"volumes":[{"name":"b","persistentVolumeClaim":{"claimName":"wiki-backup"}}]}}'
```

![Verification de la sauvegarde sur le pvc de sauvegarde](img/checkbackup.png)

Vérifier aussi que la page est **dans** la sauvegarde (depuis un pod `postgres:16-alpine` qui monte le PVC) :
```bash
pg_restore --data-only -t pages -f - /backup/backup-wiki-db.tar | grep -i "Procédure VPN"
```
Si le titre n'apparaît pas, la restauration ne pourra pas ramener la page.

Avec un nom de fichier fixe, chaque sauvegarde écrase la précédente. Mieux vaut horodater :
```bash
pg_dump -F t -f /backup/backup-wiki-db-$(date +%Y%m%d-%H%M).tar
```

### 3. Supprimer la page, arrêter le wiki

Supprimer « Procédure VPN » dans l'interface, puis :
```bash
kubectl scale deployment wiki-prod-wiki-plateform -n wiki-prod --replicas=0
```
`--clean` supprime puis recrée les tables : si Wiki.js restait connecté, il pourrait bloquer l'opération ou écrire au milieu. En prod, Argo CD ne remet pas les replicas (pas de `selfHeal`) : l'appli est juste OutOfSync pendant l'opération.

### 4. Restaurer avec un Job ponctuel

Ce manifeste ne va **pas** dans le chart : c'est une opération ponctuelle.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: restore-wiki
  namespace: wiki-prod
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 600
  template:
    metadata:
      labels:
        db-access: "true"          # sinon la NetworkPolicy bloque
    spec:
      restartPolicy: Never         # obligatoire pour un Job
      containers:
        - name: restore
          image: postgres:16-alpine
          command:
            - sh
            - -c
            - |
              echo "Restauration  "
              pg_restore --clean --if-exists --no-owner --exit-on-error -v \
                -d "$PGDATABASE" /backup/backup-wiki-db.tar
              echo "Terminé (code $?)"
          env:
            - name: PGHOST
              value: wiki-prod-postgresql
            - name: PGPORT
              value: "5432"
            - name: PGUSER
              value: wiki-user
            - name: PGDATABASE
              value: wiki-db
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: wiki-db
                  key: password
          volumeMounts:
            - name: backup
              mountPath: /backup
              readOnly: true
      volumes:
        - name: backup
          persistentVolumeClaim:
            claimName: wiki-backup
```

| Option | Rôle |
| --- | --- |
| `--clean --if-exists` | Supprime les objets avant de les recréer, sans erreur s'ils n'existent pas |
| `--no-owner` | Ne tente pas de réattribuer les objets à leur propriétaire d'origine |
| `--exit-on-error` | S'arrête à la première erreur au lieu de la noyer dans les avertissements |
| `-v` | Détaille chaque étape dans les logs |

Le chemin doit être **complet** (`/backup/...`), sinon `pg_restore` cherche dans le dossier courant.

```bash
kubectl apply -f restore.yaml
kubectl logs -f job/restore-wiki -n wiki-prod
```

![Log du pod de restauration](img/logrestauration.png)

Si `kubectl apply` répond `field is immutable`, c'est qu'un Job du même nom existe déjà : `kubectl delete job restore-wiki -n wiki-prod`, puis relancer.

### 5. Vérifier en base, puis relancer le wiki

```bash
kubectl exec -it wiki-prod-postgresql-0 -n wiki-prod -- \
  psql -U wiki-user -d wiki-db -c 'SELECT id, path, title FROM pages;'

kubectl scale deployment wiki-prod-wiki-plateform -n wiki-prod --replicas=2
```

Le redémarrage est nécessaire : Wiki.js garde en mémoire l'arborescence des pages et un cache. Si la page s'ouvre par son URL mais pas dans le menu : **Administration → Utilitaires → Rebuild Page Tree**.

> Une sauvegarde n'est validée qu'une fois restaurée avec succès. « Je supprime, je restaure, la page revient » en est la preuve.

### Méthode si la page ne revient pas

| Étape | Question | Comment vérifier |
| --- | --- | --- |
| 1 | La page est-elle dans le fichier ? | `pg_restore --data-only -t pages … \| grep` |
| 2 | La restauration a-t-elle réussi ? | Code de sortie et logs de `pg_restore -v --exit-on-error` |
| 3 | La page est-elle en base ? | `SELECT … FROM pages` |
| 4 | Le wiki l'affiche-t-il ? | Redémarrer, tester l'URL directe, reconstruire l'arborescence |

---

## S5 · Désastre en staging

**Situation** : `kubectl delete namespace wiki-staging`, observer Argo CD, remettre en service, expliquer les pertes et ce qu'il faut changer.

### Ce qu'on observe

```bash
kubectl delete namespace wiki-staging
```

- Toutes les ressources passent en **Missing** / **OutOfSync**.
- Argo CD tente de resynchroniser, mais échoue : **namespace introuvable**.
- Il reste bloqué, pour trois raisons :
  1. l'ApplicationSet n'a pas l'option `CreateNamespace=true` ;
  2. l'AppProject n'autorise pas la ressource `Namespace` ;
  3. la sync automatique **ne retente pas** un sync échoué pour le même commit (protection contre les boucles).

![Etat de l'application wiki sur staging passée en out of sync pour tous ses objets](img/s5desastreargo.png)

![Raison du blocage : namespace introuvable](img/s5reason.png)

### Remise en service manuelle

```bash
kubectl apply -f platform/namespace.yaml
kubectl -n wiki-staging create secret generic wiki-db --from-literal=password="$(openssl rand -base64 24)"
argocd app sync wiki-staging
```
Argo CD recrée tout dans l'ordre des sync waves : PostgreSQL (0), le wiki (1), la sauvegarde (2).

### Ce qui a été perdu

| Élément | Perdu ? | Pourquoi |
| --- | --- | --- |
| Objets décrits dans Git | Recréés | Argo CD les reconstruit depuis Git |
| Secret `wiki-db` | **Oui** | Créé à la main, absent de Git |
| Données de la base | **Oui** | PVC supprimé + `RECLAIMPOLICY: Delete` : volume effacé sur le nœud |
| Sauvegardes | **Oui** | Le PVC de sauvegarde était dans le même namespace |
| Objets créés hors Git (ResourceQuota, LimitRange…) | **Oui** | Rien ne les décrit, rien ne les recrée |

Après reconstruction, le wiki repart vide et affiche son assistant d'installation.

### Ce qu'il faut changer pour une reconstruction automatique

**1. Laisser Argo CD créer le namespace**, dans l'ApplicationSet (`template.spec`) :
```yaml
      syncPolicy:
        syncOptions:
          - CreateNamespace=true
        retry:
          limit: 10
          backoff:
            duration: 10s
            factor: 2
            maxDuration: 3m
```
Le `retry` relance le sync si le premier essai tombe pendant que le namespace est encore en `Terminating`.

**2. L'autoriser dans l'AppProject** :
```yaml
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
```

**3. Versionner le Secret avec Sealed Secrets.** Un Secret classique n'est qu'encodé en base64 : on ne peut pas le mettre dans Git. Avec Sealed Secrets :
```
Poste : kubeseal + clé PUBLIQUE ─► Git : SealedSecret chiffré ─► Cluster : contrôleur + clé PRIVÉE ─► Secret wiki-db
```
```bash
echo -n 'MotDePasse' | kubeseal --raw --namespace wiki-staging --name wiki-db
```
La valeur chiffrée va dans `values-staging.yaml`, et le SealedSecret est placé en **sync wave `-1`** pour exister avant la base. Le chiffrement est lié au nom **et** au namespace : un SealedSecret par environnement.

**4. Mettre dans le chart tout ce qui vit dans le namespace** (ResourceQuota, LimitRange), en sync wave `-2`.

**5. Sortir les sauvegardes du namespace**, idéalement du cluster (stockage objet de type S3).

### Pourquoi la reconstruction fonctionne après ces changements

| Élément | Où il vit | Touché par la suppression ? |
| --- | --- | --- |
| Description (chart, values, SealedSecret) | Git | Non |
| Argo CD, ApplicationSet, Applications | Namespace `argocd` | Non |
| Contrôleur Sealed Secrets + clé privée | Namespace `kube-system` | Non |
| Pods, Services, PVC, Secret, données | `wiki-staging` | **Oui** |

Supprimer le namespace efface **l'exécution**, pas la **description**. Argo CD recrée le namespace, puis le SealedSecret ; le contrôleur le déchiffre avec sa clé, toujours en place ; puis la base, le wiki et la sauvegarde suivent.

Seule limite : la **clé privée** du contrôleur. Sur un cluster neuf, il en générerait une nouvelle et ne pourrait plus déchiffrer les SealedSecrets de Git. Elle doit donc être sauvegardée **hors de Git** :
```bash
kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-keys.yaml
```

### Et `Retain` ?

Passer la StorageClass en `Retain` évite d'effacer le volume, mais le PV conservé n'est pas rattaché automatiquement au nouveau PVC : il faut le relier à la main. La vraie protection des données reste une **sauvegarde externe**.

---

## Récapitulatif

| Scénario | Ce qu'il démontre |
| --- | --- |
| S1 | Promotion contrôlée : auto en staging, diff relu puis sync manuel en prod |
| S2 | Synced ≠ Healthy ; le rolling update protège le service ; on corrige par `git revert` |
| S3 | Argo CD détecte le drift ; `selfHeal` l'annule en staging, la prod attend une décision |
| S4 | Une sauvegarde ne vaut que si elle est restaurée ; tout passe par le réseau et la NetworkPolicy |
| S5 | Git reconstruit l'infrastructure, pas les données ni ce qui n'y figure pas ; Sealed Secrets, `CreateNamespace` et `retry` rendent la reconstruction automatique |
