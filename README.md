un titre devops-project
mes premiers pas en devops
la commande docker compose up --build
l'adresse http://localhost:8000/docs
Problème : redémarrages répétés de l'API sous charge. Cause : timeout de liveness (1 s) trop court sur un nœud saturé. Correctif : timeout et seuil assouplis. Leçon : une liveness probe doit tolérer la lenteur, la readiness probe sert à retirer un Pod du trafic.
sur un PC à 6 cœurs, une stack complète (ArgoCD, deux environnements, Prometheus, HPA) ne tient pas dans un seul nœud kind. C'est un vrai compromis à documenter : un environnement actif à la fois en démo, ou plusieurs nœuds.
Pour le post-mortem du README
Symptôme : redémarrages répétés de l'API après recréation du cluster (Exit Code: 3).
Cause : démarrage dépendant de la base, retry de 20 s inférieur au temps d'initialisation de Postgres sur un nœud saturé.
Détection : événements Unhealthy, logs --previous.
Correctif : retry plus long, startupProbe.
Leçon : une application doit tolérer l'indisponibilité temporaire de ses dépendances au démarrage.