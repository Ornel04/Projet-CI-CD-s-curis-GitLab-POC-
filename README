# Cas d'étude : Pipeline CI/CD - Preuve de Concept

## Contexte

Un client potentiel cherche à optimiser la livraison de ses applications. Vous choisissez de vous associer à l'un de vos collègues pour lui proposer une preuve de concept montrant les possibilités offertes par l'approche continue dans le cadre de livraison de ses applications.

## Cahier des charges

**À réaliser par binômes**

### Pipeline CI/CD requis

Construire un POC de pipeline CI/CD comprenant :

#### Étapes obligatoires

- **Build, Test, Delivery, Deploy** à minima (autres étapes additionnelles si jugées pertinentes)

#### Étape de Test
- Permettre le téléchargement d'un rapport d'exécution des tests

#### Étape de Delivery
- Faire une **release avec un tag de version** uniquement sur la branche principale
- Livraison d'un **package ou d'un container** avec un tag mentionnant le nom de la branche et du commit sur toutes les autres branches

#### Étape de Deploy
- Déploiement sur une machine cible de la **branche principale uniquement**
- Le déploiement **ne devra pas fuiter d'informations sensibles** récupérables par quelqu'un qui viendrait cloner le dépôt de code

#### Étape d'Audit Sécuritaire
- Audit sécuritaire continu de l'application ou de sa cible d'hébergement via :
  - SonarQube
  - Trivy
  - OpenSCAP
  - Ou autres outils similaires

**Configuration SonarQube :**
- URL : `http://172.XXX.XXX.XXX:9000/sonar`
- Utilisateur générique : `xxx`
- Mot de passe : `xxx`

#### Gestion de la cible de déploiement (optionnel)
- Via un pipeline (éventuellement d'un autre dépôt de code)
- Processus combinant :
  - **Terraform** pour le cycle de vie de la machine
  - **Ansible** pour la configuration de l'OS prêt à recevoir l'application

## Exigences générales

Le tout devra :

-  Être **documenté** via un README explicite et concis dans chaque dépôt
-  Pouvoir être **adapté avec peu d'efforts** pour plusieurs environnements (staging et production par exemple)
-  Être **globalement cohérent**
-  Contenir une **courte page de présentation "commerciale"** pour convaincre votre client que cette solution est pertinente (1 page max expliquant les points forts de votre proposition)

## Livraison

### Format de remise
- Le ou les dépôts permettant la gestion de cette preuve de concept doivent être remis sous forme d'**archive ZIP**
- L'archive sera nommée avec les noms des associés : `nom1-nom2.zip`

### Contenu de l'archive
- Tous les dépôts nécessaires
- Un fichier décrivant :
  - Quel dépôt fait quoi
  - Comment ce POC fonctionne
  - Les prérequis à prendre en compte avant utilisation

## Informations techniques

### Liste des IPs des VMs de tests

*(Liste à compléter)*

### Accès SSH aux VMs
```bash
ssh -i <chemin de la clé ssh> xxx@<IP_VM>
```

### Informations d'accès
- **Utilisateur SSH** : `xxx`
- **Passage root** : `sudo -s`
- **Mot de passe sudo** : `xxx`

### Options de configuration
Vous pourrez au choix :
- Créer un autre utilisateur pour le déploiement si vous le jugez nécessaire
- Utiliser l'utilisateur existant

---

**Bonne chance pour la réalisation de ce POC !**
