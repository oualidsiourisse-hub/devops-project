# Post-mortem : API en redémarrage répété après recréation du cluster

**Date** : 1er décembre 2026
**Durée de l'impact** : [environ 60 minutes, de 11:53 à 12:53]
**Gravité** : faible (environnement de staging, aucune donnée perdue)

## Résumé

Après la recréation du cluster, l'API de staging redémarrait en boucle
(5 redémarrages en 15 minutes) et ne devenait jamais stable.

## Impact

- API de staging indisponible par intermittence.
- Application ArgoCD `devops-staging` en état dégradé.

## Chronologie

| Heure | Événement |
|---|---|
| [HH:MM] | Cluster recréé avec Terraform, ArgoCD réinstallé |
| [HH:MM] | `devops-staging` synchronisée, Pod `api` en redémarrage |
| [HH:MM] | Événements `Unhealthy` et `Exit Code: 3` repérés avec `kubectl describe` |
| 12:17 | Logs `--previous` : `Connection refused` vers `db`, puis `Application startup failed` |
| [HH:MM] | Correctif poussé : 30 tentatives et `startupProbe` |
| 12:30 | Pod `api` stable, 0 redémarrage |

## Cause racine

Au démarrage, l'API tente de joindre PostgreSQL pour créer sa table. Le retry
durait environ 20 secondes (10 tentatives de 2 s). Sur un nœud kind saturé
(CPU à 1488 % pendant le démarrage de la stack de monitoring), PostgreSQL
mettait plus longtemps à accepter des connexions. L'API épuisait ses
tentatives, quittait avec le code 3, et Kubernetes la relançait en boucle.

## Détection

- Événements `Liveness probe failed` et `Readiness probe failed` (`connection refused`).
- `Exit Code: 3` : arrêt volontaire de l'application, pas une mise à mort par Kubernetes.
- `kubectl logs --previous` a donné la cause exacte.

## Ce qui a bien fonctionné

- Les probes ont signalé le problème.
- Tout le cluster s'est reconstruit depuis Git.
- Les Sealed Secrets sont restés déchiffrables grâce à la sauvegarde de la clé.

## Ce qui a mal fonctionné

- Un nœud sous-dimensionné a rendu le plan de contrôle instable
  (`kube-scheduler` et `kube-controller-manager` en `CrashLoopBackOff`).
- Le démarrage de l'API dépendait d'une base prête en moins de 20 s.
- Des commandes `kubectl` lancées sur le mauvais contexte (`docker-desktop`).

## Actions correctives

| Action | Statut |
|---|---|
| Retry de démarrage porté à 30 tentatives | Fait |
| `startupProbe` ajoutée | Fait |
| Passer WSL de 4 à 6 cœurs | Fait |
| Sauvegarde de la clé Sealed Secrets hors Git | Fait |
| Probe `pg_isready` sur la base | À faire |
| Séparer staging et prod dans des clusters distincts | Idée |

## Leçons

1. Une application doit tolérer l'indisponibilité temporaire de ses dépendances.
2. Une `startupProbe` évite qu'une lenteur de démarrage soit prise pour une panne.
3. Dimensionner le nœud avec de la marge, et surveiller la santé du plan de contrôle.
4. Toujours vérifier `kubectl config current-context` avant d'agir.