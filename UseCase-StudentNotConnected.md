# Use Case

## Dans le cas d'un étudiant non connecté

![](https://www.plantuml.com/plantuml/png/VOz1IWGn44NtTOfFRzH5Nq46r9s8u06Q8YdRQ3ffAfMLUA0vnrpCz4HX67Hs-RnN_9zTCLQhIoGB5WNtWMVbPH5uWUC2VrKjn53OGauOyQnvpJv48OhoQh0C3VERmGSLjqb4x2mhXWUhFd0oN3-rKvTJQi9XVpE02qg3acnAEKq_I3pHokw3Py5mTzvTZcUroDHc2Ju9MzZUJTR3NXHrQrbMawFgLDXaOkToJNQglmX-AxMhFU5KUWobOLYk1L4ALitlOdr5R8o-YFxy1CRnjXl_uhDjbyIUQ2V9roL-0m00)

```plantuml
@startuml
title Diagramme de cas d'utilisation - Propodile

left to right direction

actor "Etudiant (Non connecté)" as student_non_connected

package "Cas d'utilisations" as use_case {
  usecase "Créer un compte" as create_account
  usecase "Se connecter" as connect 
  usecase "Lister tous les projets" as list
}

student_non_connected --> list
student_non_connected --> create_account
student_non_connected --> connect
@enduml
```

Un étudiant non connecté peut :

* **Lister tous les projets** (list) : permet à l'étudiant de voir la liste complète des projets disponibles, même sans être connecté.
* **Créer un compte** (create_account) : permet à l'étudiant de s'inscrire sur la plateforme et de devenir un utilisateur enregistré.
* **Se connecter** (connect) : permet à l'étudiant déjà inscrit de se connecter à son compte pour accéder à plus de fonctionnalités.