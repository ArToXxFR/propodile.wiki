<html><body>
<!--StartFragment--><h2 data-sourcepos="1:1-1:26">Projet)</h2><p data-sourcepos="3:1-3:124">Ce document détaille le modèle <code>Projet</code> (Project) de l'application, qui permet de gérer les projets des utilisateurs.</p><h3 data-sourcepos="5:1-5:20">Champs du modèle</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique du projet
title | String (100 caractères) | Titre du projet (requis)
description | String (1080 caractères) | Description du projet (requis)
image | String | URL de l'image du projet
owner_id | Entier unsigned | Identifiant de l'utilisateur propriétaire du projet (clé étrangère vers la table users)
status_id | Foreign ID | Identifiant du statut du projet (clé étrangère vers la table statuses)

</div><div _ngcontent-ng-c3940957930="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c3940957930="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c3940957930="" class="table-block"></div></table-block></div>
</div><h3 data-sourcepos="18:1-18:14">Validation</h3><p data-sourcepos="20:1-20:90">Le modèle définit des règles de validation pour garantir l'intégrité des données saisies :</p><ul data-sourcepos="22:1-25:0">
<li data-sourcepos="22:1-22:95"><strong><code>title</code></strong> est requis, doit être une chaîne de caractères et ne pas dépasser 100 caractères.</li>
<li data-sourcepos="23:1-23:103"><strong><code>description</code></strong> est requise, doit être une chaîne de caractères et ne pas dépasser 1080 caractères.</li>
<li data-sourcepos="24:1-25:0"><strong><code>status_id</code></strong> est requis et doit correspondre à un identifiant existant dans la table <code>statuses</code>.</li>
</ul><p data-sourcepos="26:1-26:131">Des messages d'erreur personnalisés sont également fournis pour une meilleure expérience utilisateur lors de la saisie des données.</p><h3 data-sourcepos="28:1-28:13">Relations</h3><ul data-sourcepos="30:1-34:0">
<li data-sourcepos="30:1-30:114"><code>owner</code> (belongsTo) : Un projet appartient à un unique utilisateur (relation one-to-many avec le modèle <code>User</code>).</li>
<li data-sourcepos="31:1-31:101"><code>status</code> (belongsTo) : Un projet a un unique statut (relation one-to-many avec le modèle <code>Status</code>).</li>
<li data-sourcepos="32:1-32:111"><code>team</code> (hasOne) : Un projet peut être associé à une seule équipe (relation one-to-one avec le modèle <code>Team</code>).</li>
<li data-sourcepos="33:1-34:0"><code>tags</code> (hasMany) : Un projet peut avoir plusieurs tags associés (relation one-to-many avec le modèle <code>Tag</code>).</li>
</ul><!--EndFragment-->
</body>
</html>