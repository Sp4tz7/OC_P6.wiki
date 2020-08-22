# TODO:

## Framework
* Installer la structure de Symfony
* Installer les librairies tierces autorisées (twig, doctrine, ...)
* Gérer les sécurités

## Users
* Enregistrer un invité
* Connecter un invité
* Modifier/Supprimer un membre
* Déconnecter un membre
* Réinitialiser un mot de passe

## Tricks
* Ajouter une figure
* Modifier/Supprimer une figure

## Commentaires
* Ajouter un commentaire
* Modifier/Supprimer un commentaire

## Theme
* Installer un theme
* Créer une page d'accueil
* Créer une page de toutes les figures
* Créer une page d'une figure avec commentaire
* Créer une page de login
* Créer une page d'enregistrement
* Créer une page de réinitialisation de mot de passe

# NOTA BENE:
Idée de formats des liens:
* **Homepage**:                            /
* **Annuaire des tricks**:                 /tricks/
* **1 figure particulière**:               /tricks/{trick-name}/
* **Mise à jour d'une figure**:            /tricks/{trick-name}/edit/
* **Inscription au site**:                 /registration/
* **Connexion au site**:                   /login/
* **Page du profil**:                      /profile/
* **Modification du mot de passe**:        /profile/password/
* **Déconnexion du site**:                 /logout/
* **Oubli du mot de passe**:               /password/recovery/
* **Réinitialisation du mot de passe**:    /password/reset/{token}/
* **Validation de la création du compte**: /account/activate/{token}/
