# Use Case

## Dans le cas d'un étudiant connecté

![](https://www.plantuml.com/plantuml/png/VPAnZXCn48PxFyKe3L0S3q21Jagke412EebsPTb_SdFnsjPuJ8Du5zhqlC6-65f7XpRU9LrYVzzuTkP_B6f5wnYCiWRGWUr9x3Y2FCZPGlvTLGvSh7AAz43V9ENaES2OWAEI9X8-lIXv5hWPCiOwJKAx9wsURLHwlqynmkbq-R0ZMwXezOWwkEinl37PkhCzWNRx_itIb5emE5j0FmtDVzhltNFDMNY4K4cHN1gpek4U0Oh1EfTgrANoDNa-yjgesTjjundafyjRhzBea4wftb271KAQQg60GZPdA-1G5jPWGrYQUvak4AgHigHNQ4ETO6wddRZ_Vi3IgDdtHZ-bNcbJsbI-n1-i49f-a-0rSVI2thRbF73ZjYeSCDhe-n9rLM6-sVA_9nOAcF4ZXpaIaTvIWIhDBy1mlSTIVPfhjOc2CgIa645-rV-PtNce1NApZ1SRJsWlo_GdOFKmUHjBNyerQv0KO7uPiyetFJnyxZEv3NKnt8QkETg-x9Ep3Iqdjqtqkzd6bf6-JHDzx5kXJyJHXUfXRhDw5rsCzYxtRvjtgNLcx-Bc4T7NCVm5)

```plantuml
@startuml
title Diagramme de cas d'utilisation - Propodile

left to right direction

actor "Etudiant (Connecté)" as student_connected

package "Cas d'utilisations" as use_case {
  usecase "Supprimer son compte" as delete_account
  usecase "Modifier son compte" as update_account
  usecase "Se déconnecter" as logout
  usecase "Déconnecter tous les appareils" as logout_all
  usecase "Créer un projet" as create_project
  usecase "Modifier son projet" as update_project
  usecase "Supprimer son projet" as delete_project
  usecase "Inviter à rejoindre son projet" as ask_invite_project
  usecase "Demander à rejoindre un projet" as ask_join_project
  usecase "Voir le profil d'un utilisateur" as see_profile
  usecase "Ejecter une personne de son projet" as kick_user
  usecase "Changer le rôle d'un utilisateur dans son projet" as change_role
}

student_connected --> delete_account
student_connected --> update_account
student_connected --> logout
student_connected --> create_project
student_connected --> see_profile
student_connected --> ask_join_project
student_connected --> logout_all
delete_project .> create_project : include
update_project .> create_project : include
change_role .> create_project : include
kick_user .> create_project : include
ask_invite_project .> create_project : include

@enduml
```

Un étudiant connecté peut :

* **"Supprimer son compte"** (delete_account) : Permet à l'utilisateur connecté de supprimer définitivement son compte de la plateforme. Cette action est irréversible et entraînera la perte de toutes les données associées à ce compte.
* **"Modifier son compte"** (update_account) : Permet à l'utilisateur connecté de mettre à jour les informations de son compte. Cela peut inclure la modification des informations personnelles, de l'adresse e-mail, du mot de passe, etc.
* **"Se déconnecter"** (logout) : Permet à l'utilisateur connecté de se déconnecter de la plateforme.
* **"Déconnecter tous les appareils"** (logout_all) : Permet à l'utilisateur connecté de déconnecter son compte de tous les appareils où il est actuellement connecté.
* **"Créer un projet"** (create_project) : Permet à l'utilisateur de créer un projet sur la plateforme. En spécifiant le titre, la description, les technologies utilisés, ainsi que l'image du projet.
* **"Modifier son projet"** (update_project) : Permet à l'utilisateur de pouvoir modifier son projet après l'avoir créé.
* **"Supprimer son projet"** (delete_project) : Permet à l'utilisateur de supprimer définitivement son projet.
* **"Inviter à rejoindre son projet"** (ask_invite_project) : Permet à l'utilisateur connecté d'inviter d'autres personnes à rejoindre son projet par le biais d'un email envoyé.
* **"Demander à rejoindre un projet"** (ask_join_project) : Permet à l'utilisateur connecté de demander à rejoindre le projet d'une autre personne également par le biais d'un email.
* **"Voir le profil d'un utilisateur"** (see_profile) : Permet à l'utilisateur de voir le profil de chaque personne sur la plateforme.
* **"Ejecter une personne de son projet"** (kick_user) : Permet à l'utilisateur d'éjecter quelqu'un de son projet.
* **"Changer le rôle d'un utilisateur dans son projet"** (change_role) : Permet à l'utilisateur de changer le rôle d'une personne à l'intérieur du projet.