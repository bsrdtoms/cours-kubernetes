# Cours Kubernetes — ENSAI 3A

Thomas Bossard — promo 2026

## TP 1 · Conteneurisation

Compte rendu : [`tp1/TP1_compte_rendu_BOSSARD.odt`](tp1/TP1_compte_rendu_BOSSARD.odt)

### Exercice 1 — API Python

[`tp1/python-api/`](tp1/python-api) — FastAPI, build simple avec optimisation du cache
de layers (dépendances installées avant la copie du code) et exécution en utilisateur
non root.

```bash
cd tp1/python-api
docker build -t python-api:1.0 .
docker run -d -p 8000:8000 python-api:1.0
curl localhost:8000/hello
```

Image publiée : `thomasbossard/python-api:1.0`

### Exercice 2 — API Java

[`tp1/java-api/`](tp1/java-api) — Spring Boot 3.2 / Java 21, multi-stage build
(JDK + Maven pour le build, JRE Alpine pour le run).

```bash
cd tp1/java-api
docker build -t java-api:multi .
docker run -d -p 8080:8080 java-api:multi
curl localhost:8080/hello
```

Image publiée : `thomasbossard/java-api:1.0`

`Dockerfile.mono` est la version mono-stage, conservée uniquement pour la comparaison
de tailles demandée par l'énoncé :

| Image | Disk usage | Content size |
|---|---|---|
| `java-api:mono` | 932 Mo | 302 Mo |
| `java-api:multi` | 326 Mo | 91,9 Mo |

## TP 2 · Premiers pas sur Kubernetes

Compte rendu : [`tp2/TP2_compte_rendu_BOSSARD.odt`](tp2/TP2_compte_rendu_BOSSARD.odt)

[`tp2/deployment.yaml`](tp2/deployment.yaml) — Deployment de 3 replicas de l'API Python
du TP 1, déployé sur le namespace `user-thomasfr` du SSP Cloud. Pas de Service : le test
passe par `kubectl port-forward`.

```bash
kubectl apply -f tp2/deployment.yaml
kubectl get pods -l app=python-api
kubectl port-forward deployment/python-api 8080:8000 &
curl localhost:8080/hello
```

## TP 3 · Exposition

Compte rendu : [`tp3/TP3_compte_rendu_BOSSARD.odt`](tp3/TP3_compte_rendu_BOSSARD.odt)

[`tp3/1-service.yaml`](tp3/1-service.yaml) et [`tp3/2-ingress.yaml`](tp3/2-ingress.yaml) — Service ClusterIP puis Ingress pour l'API Python du TP 2, joignable sur https://python-api-thomasfr.lab.sspcloud.fr/hello.

[`tp3/3-tiers.yaml`](tp3/3-tiers.yaml) — application 3 tiers (frontend, backend, PostgreSQL) ; seul le frontend est exposé, sur https://reviews-thomasfr.lab.sspcloud.fr.

## TP 4 · Persistance

Compte rendu : [`tp4/TP4_compte_rendu_BOSSARD.odt`](tp4/TP4_compte_rendu_BOSSARD.odt)

[`tp4/1-postgresql-statefulset.yaml`](tp4/1-postgresql-statefulset.yaml) — PostgreSQL du TP 3 passé en StatefulSet, avec un Service headless et un volume de 1 Gi créé par `volumeClaimTemplates`. Les avis survivent à la suppression du pod.

[`tp4/2-api-readonly.yaml`](tp4/2-api-readonly.yaml) puis [`tp4/3-api-readonly-emptydir.yaml`](tp4/3-api-readonly-emptydir.yaml) — API Python avec `readOnlyRootFilesystem: true`, puis un `emptyDir` monté sur `/tmp` pour garder un seul dossier inscriptible.

```bash
kubectl apply -f tp4/1-postgresql-statefulset.yaml
kubectl get statefulset,pvc
```

## TP 5 · Mises à jour

Compte rendu : [`tp5/TP5_compte_rendu_BOSSARD.odt`](tp5/TP5_compte_rendu_BOSSARD.odt)

[`tp5/deployment.yaml`](tp5/deployment.yaml) — API Python avec readiness et liveness probes sur `/health` et une stratégie RollingUpdate (`maxSurge: 1`, `maxUnavailable: 0`). Le filesystem reste en lecture seule avec l'`emptyDir` du TP 4.

Images publiées : `thomasbossard/python-api:v2` (route `/health`) et `thomasbossard/python-api:v3` (route `/ensai`).

```bash
kubectl apply -f tp5/deployment.yaml
kubectl rollout status deployment/python-api
kubectl rollout history deployment/python-api
kubectl rollout undo deployment/python-api --to-revision=<n>
```

## TP 7 · Helm et CloudNativePG

Compte rendu : [`tp7/TP7_compte_rendu_BOSSARD.odt`](tp7/TP7_compte_rendu_BOSSARD.odt)

[`tp7/backend-app/`](tp7/backend-app) — chart Helm du backend de l'application 3 tiers. PostgreSQL est fourni par le chart `cnpg/cluster` 0.9.0 (CloudNativePG), déclaré en dépendance avec l'alias `postgresql`. Le backend lit ses identifiants dans le secret créé par CNPG.

[`tp7/values-prod.yaml`](tp7/values-prod.yaml) — surcharge qui passe le backend à 3 replicas.

```bash
cd tp7
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm dependency build ./backend-app
helm install ma-release ./backend-app
helm upgrade ma-release ./backend-app -f values-prod.yaml
helm history ma-release
helm uninstall ma-release
```

## Debug Lab 1 · Le Service qui perd des requêtes

Compte rendu : [`debug-lab-1/DebugLab1_compte_rendu_BOSSARD.odt`](debug-lab-1/DebugLab1_compte_rendu_BOSSARD.odt)

Une requête sur deux échouait : les pods Beta écoutaient sur le port 8080 alors que le Service envoyait le trafic sur 5678. Correction : bon port d'écoute pour Beta, et un label `version` propre à chaque Deployment pour que leurs selectors ne se recouvrent plus.
