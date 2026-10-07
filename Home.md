Welcome to the energy-CICD_DASHBOARD wiki!


Ici, on remarque que pour une CI/CD GitHub Actions -> Databircks , il est préférable d'utiliser un service principal plutôt  qu'un token utilisateur.

Voici pourquoi: 

- le token utilisateur est lié à une personne et peut poser des problèmes de droits, d’expiration ou d’authentification en CI/CD ;
- le Service Principal est conçu pour les automatisations ;
- GitHub Actions s’authentifie avec :
  - DATABRICKS_HOST
  - DATABRICKS_CLIENT_ID
  - DATABRICKS_CLIENT_SECRET
- le secret OAuth doit avoir les bons scopes, ici all-apis pour que la CLI puisse exécuter les appels nécessaires. J'ai deja essayé avec d'autres tags lors de la création du service principale  mais cela ne marche pas. 