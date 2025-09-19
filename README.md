# Déploiement et utilisation de TestLink 1.9.20

## Qu’est-ce que TestLink ?
[TestLink](https://testlink.org) est un outil web open source de gestion de tests logiciels.  
Il permet de :
- Créer et organiser des cas de test (ce qu’on teste, comment, avec quel résultat attendu)
- Suivre l’avancement des tests
- Tracer les résultats (succès, échecs, erreurs)
- Collaborer avec développeurs, testeurs et chefs de projet

TestLink s’utilise via un navigateur et propose un tableau de bord dédié aux tests.  
En entreprise, d’autres solutions comme **Jira + Xray** sont souvent utilisées, mais TestLink reste un outil intéressant pour comprendre la logique de gestion de tests.

---

## Environnement d’installation
- VM Debian 12
- Stack LAMP (Linux, Apache, MySQL/MariaDB, PHP)
- Version installée : **TestLink 1.9.20**
- URL d’accès : `http://localhost/testlink`

---

## Problème rencontré
TestLink 1.9.20 n’est pas compatible avec PHP 8.x.  
- Erreurs fatales rencontrées : `get_magic_quotes_gpc()`, `each()`  
- Blocage lors de l’installation.

### Solution mise en place
1. Désinstallation de PHP 8.2
2. Installation de PHP 7.4 et modules nécessaires :
   ```bash
   sudo apt install php7.4 php7.4-mysql php7.4-xml php7.4-mbstring libapache2-mod-php7.4
   ```
3. Redémarrage d’Apache et adaptation du `php.ini`
4. Reprise de l’installation via `http://127.0.0.1/testlink/install/index.php`
5. Installation terminée avec succès

---

## Création d’un projet de test
1. **Projet** : Projet de démonstration
2. **Campagne de test** : Campagne démo
3. **Cas de test (test case)**  
   - Nom : Test création utilisateur  
   - Résumé : Vérifier que l’ajout d’un utilisateur fonctionne  
   - Étapes :
     1. Connexion admin  
     2. Accéder au menu utilisateurs  
     3. Ajouter un utilisateur  
     4. Remplir formulaire  
     5. Valider  
   - Résultat attendu : L’utilisateur est créé et visible dans la liste
4. **Versions du produit** : version 1 et version 2
5. **Assignation** du cas de test à un utilisateur (admin) et à la version active
6. **Ajout à la campagne** via le menu TestLink

---

## Difficultés rencontrées
- Interface peu intuitive (beaucoup de menus, logique complexe)
- Cas de test non exécutable car non affecté à une campagne/version
- Confusion entre **plan de test, version, build et campagne**

### Solutions
- Relecture de la documentation
- Création d’un build actif lié à une version
- Affectation correcte du test à l’utilisateur
- Exécution complète du test avec résultats tracés

---

## Résultats
- Exécution du cas de test avec succès
- Tableau de bord : progression **100 % réussie**
- Historique d’exécution : test validé avec statut **Réussi**
- Métriques visibles sur la campagne

---

## Conclusion
TestLink est un outil puissant pour gérer des campagnes de tests manuels, mais son interface demande un apprentissage.  
Ce projet m’a permis de :
- Comprendre la logique de gestion de tests logiciels
- Surmonter des problèmes d’environnement (compatibilité PHP)
- Exécuter un scénario de test complet et traçable
- Comparer TestLink avec d’autres outils comme Jira/Xray utilisés en entreprise
