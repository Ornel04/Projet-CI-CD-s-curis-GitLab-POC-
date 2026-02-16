build → Construit l’image Docker de l’application avec Kaniko et la pousse dans le GitLab Container Registry.

test → Exécute les tests unitaires Jest dans un environnement Node.js et génère un rapport JUnit.

audit → Analyse la sécurité (Trivy) et la qualité du code (SonarQube) sans bloquer le pipeline en cas d’erreur.

delivery → Retague l’image Docker existante avec un tag spécifique à la branche (sans rebuild).

release → Construit une image Docker versionnée uniquement pour la branche main et génère la variable VERSION.

deploy_production → Déploie l’application en production via Ansible, configure systemd et démarre le service Node.js.
