# Use Case

## Diagramme de cas d'utilisations pour le rôle "Editeur"

![](https://www.plantuml.com/plantuml/png/TP1BJWCn44JtFaLhDe55he0Y1PP8I1nWPDcLeS4Vqswl40VY75mCpqGP855sRLVvkQftLQreYy4eQm3Tivt4nWZo86Sh-KrJ3bojSawqfIV99NiEC2RWeAIPXASN9Sy2DvkCiKwpqF2WpRDDIZVxd58Nlxzk1-hCsWKa7Ttn6dvzuLdHP36XprcCATQzsGaqxC_JrCNNAiOU5FHXQ3uiy_3SIX6E40gW8laLEZTA6uubYuBU6mATOAS_FG8Ku-9t-fVts3iV-08tNCEj5LROfp77IhIzkzp0gdNnBCMlyXzeTaY-nV03)

```plantuml
@startuml
title Diagramme de cas d'utilisation - Propodile

left to right direction

actor "Etudiant (Connecté)" as student_connected
actor "Editeur" as editor

package "Cas d'utilisations" as use_case {
  usecase "Supprimer le projet de n'importe quel utilisateur" as delete_project
  usecase "Modifier le projet de n"importe quel utilisateur" as edit_project
}

editor -> student_connected
editor --> delete_project
editor --> edit_project

@enduml
```

Le rôle **éditeur** hérite d'un utilisateur connecté et reprend chacun de ses droits.

L'éditeur peut par exemple être représenté par l'équipe pédagogique de notre école.

Un éditeur peut : 

* **"Supprimer le projet de n'importe quel utilisateur"** (delete_project) : Le rôle éditeur peut supprimer n'importe quel projet de la plateforme dans le but d'éviter les abus.
* **"Modifier le projet de n"importe quel utilisateur"** (edit_project) : L'éditeur peut également modifier n'importe quel projet pour éviter les abus.