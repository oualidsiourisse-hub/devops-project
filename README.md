# DevOps Project : de `git push` à Kubernetes

Pipeline DevOps complet autour d'une petite API (FastAPI + PostgreSQL) :
CI sécurisée, infrastructure décrite en code, déploiement GitOps.

![CI](https://github.com/oualidsiourisse-hub/devops-project/actions/workflows/ci.yml/badge.svg)

## Architecture

```mermaid
flowchart LR
    A[git push] --> B[GitHub Actions]
    B --> B1[ruff + pytest]
    B --> B2[gitleaks]
    B1 & B2 --> C[Build Docker + scan Trivy]
    C --> D[(GHCR)]
    E[Git: dossier gitops/] --> F[ArgoCD]
    D --> G
    F --> G[Kubernetes kind]
    H[Terraform] --> G
```

## Ce que contient le projet

| Domaine | Réalisation |
|---|---|
| Application | API FastAPI, PostgreSQL, Dockerfile non-root, docker compose |
| CI | Lint, tests, scan de secrets (gitleaks), scan d'image (Trivy), push GHCR |
| Infrastructure | Cluster kind créé avec Terraform, recréable à l'identique |
| GitOps | ArgoCD, Kustomize, staging automatique, prod en validation manuelle |
| Secrets | Sealed Secrets (aucun secret en clair dans Git) |
| Observabilité | Prometheus, `/metrics`, ServiceMonitor, alerte sur le taux d'erreur 5xx |
| Fiabilité | Probes, limites de ressources, HPA, test de charge k6 (1 à 3 Pods) |

## Lancer en local

```
docker compose up --build
```

Documentation de l'API : http://localhost:8000/docs

## Post-mortems

### Incident 1 : redémarrages de l'API sous charge
- **Cause** : timeout de liveness (1 s) trop court sur un nœud saturé.
- **Correctif** : timeout et seuil de la probe assouplis.
- **Leçon** : une liveness probe doit tolérer la lenteur ; la readiness probe sert à retirer un Pod du trafic.

### Incident 2 : l'API quitte au démarrage après recréation du cluster
- **Symptôme** : redémarrages répétés (`Exit Code: 3`).
- **Cause** : l'API dépend de la base au démarrage, et son retry de 20 s était inférieur au temps d'initialisation de Postgres sur un nœud saturé.
- **Détection** : événements `Unhealthy`, logs `kubectl logs --previous`.
- **Correctif** : retry porté à 30 tentatives, ajout d'une `startupProbe`.
- **Leçon** : une application doit tolérer l'indisponibilité temporaire de ses dépendances.

## Limites connues

- Un seul nœud kind de 6 cœurs : la stack complète (ArgoCD, deux environnements, Prometheus, HPA) ne tient pas en même temps. Monitoring, HPA et politiques Kyverno s'activent à la demande ; un seul environnement est actif en démo.
- Les NetworkPolicies n'ont pas d'effet avec le CNI par défaut de kind.
- Les Sealed Secrets sont liés à la clé du cluster : elle est sauvegardée hors Git.
- Mot de passe Grafana en clair (environnement local de test).

## Suite prévue

Kyverno (politiques écrites dans `gitops/policies/`), NetworkPolicies, cluster multi-nœuds ou cloud.