# Utilisateurs
Ce modèle représente les utilisateurs de votre application. Il stocke leurs informations d'identification, un mot de passe avec un salage, son rôle, son année d'école.

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique de l'utilisateur
username | String (50 caractères, unique) | Nom d'utilisateur
firstname | String (50 caractères) | Prénom
lastname | String (50 caractères) | Nom de famille
email | String (100 caractères, unique) | Adresse e-mail
description | String (255 caractères) | Description de l'utilisateur
email_verified_at | Date/Heure (nullable) | Date et heure de vérification de l'adresse e-mail
password | String | Mot de passe (haché)
role | String (10 caractères, par défaut : "guest") | Rôle de l'utilisateur (options : "admin", "moderator", "guest")
banned | Booléen (par défaut : faux) | Indique si l'utilisateur est banni
banned_until | Date (nullable) | Date jusqu'à laquelle l'utilisateur est banni
remember_token | String | Token de connexion persistant
current_team_id | ID étranger (nullable) | Identifiant de l'équipe actuelle de l'utilisateur
grade_id | ID étranger (nullable) | Identifiant du niveau de l'utilisateur (s'il est applicable)
profile_photo_path | String (2048 caractères, nullable) | Chemin d'accès à la photo de profil de l'utilisateur
created_at | Date/Heure | Date et heure de création de l'utilisateur
updated_at | Date/Heure | Date et heure de la dernière mise à jour de l'utilisateur

## Relations
 - `teams_users` (belongsToMany) : Permet de lier les utilisateurs aux équipes via le modèle intermédiaire `TeamUser`, établissant une relation many-to-many entre les utilisateurs et les équipes.
 - `projects` (hasMany) : Un utilisateur peut posséder plusieurs projets, définissant une relation one-to-many entre les utilisateurs et les projets.
 - `grade` (belongsTo) : Associe un utilisateur à un modèle `Grade`, représentant potentiellement son niveau académique ou professionnel.

## Méthodes
 - isAdmin() : Détermine si un utilisateur a le rôle "admin" ou "moderator", utile pour les contrôles d'autorisation.
