un titre devops-project
mes premiers pas en devops
la commande docker compose up --build
l'adresse http://localhost:8000/docs
Problème : redémarrages répétés de l'API sous charge. Cause : timeout de liveness (1 s) trop court sur un nœud saturé. Correctif : timeout et seuil assouplis. Leçon : une liveness probe doit tolérer la lenteur, la readiness probe sert à retirer un Pod du trafic.
sur un PC à 6 cœurs, une stack complète (ArgoCD, deux environnements, Prometheus, HPA) ne tient pas dans un seul nœud kind. C'est un vrai compromis à documenter : un environnement actif à la fois en démo, ou plusieurs nœuds.