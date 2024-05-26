# Use Case

## Diagramme de cas d'utilisation pour le rôle administrateur

![](https://www.plantuml.com/plantuml/png/RP1DRW8n38NtESNJRBhY2XMqz0H8tIAJkDGYFwF4MLKz4EVWOfs40bFABY_-dltiPL7AMeCtAkePQw5zfX0OZc6fm3rL5I-5L5B40XjDX-J46-FvGw49MVQV2YUPRMEC8QifOtXpebpp02hWwPtofR9oGQ8KpNG5g7qPCv8zq9unlDwFBXshXRUM2kFBe8d-7bueHice4JQ5KRcZEufpPdqwxXvXDTw1AsjFHySPL35IP0_w7xSNvgvD7SSiWJCy_xPl-IFEAzoSZZqhRydQLAFEMxmdcTo42MzcBdDlGKz_la9XtZR9xjAdc6zZUauidg_NFklfOu9dgiQ_kYzpqtSHRuM7SvSSNGt-1m00)

```plantuml
@startuml
title Diagramme de cas d'utilisation - Stokodil

left to right direction

actor "Editeur" as editor
actor "Administrateur" as admin

package "Cas d'utilisations" as use_case {
  usecase "Bannir un compte" as ban
  usecase "Débannir un compte" as unban
  usecase "Accéder au panel administrateur" as panel
  usecase "Supprimer le compte d'un utilisateur" as delete_account
  usecase "Voir la liste des utilisateurs bannis" as see_banned_accounts
}

admin -> editor
admin --> ban
admin --> unban
admin --> panel
admin --> delete_account
admin --> see_banned_accounts
@enduml
```

Un **administrateur** hérite d'un éditeur et reprends tout ses droits.

L'administrateur peut être représenté par exemple par notre coach MyDIL, qui va pouvoir gérer le MyDIL.

Un administrateur peut :

* **"Bannir un compte"** (ban) : Un administrateur peut bannir un utilisateur. Celui-ci ne pourra plus se connecter jusqu'à son débanissement.
* **"Débannir un compte"** (unban) : Un administrateur peut débannir un utilisateur après l'avoir banni.
* **"Accéder au panel administrateur"** (panel) : Un administrateur peut accéder au panel d'administration.
* **"Supprimer le compte d'un utilisateur"** (delete_account) : Un administrateur peut supprimer le compte d'un utilisateur.
* **"Voir la liste des utilisateurs bannis"** (see_banned_accounts) : L'administrateur peut voir la liste de tous les utilisateurs bannis.