<html><body>
<!--StartFragment--><h2 data-sourcepos="1:1-1:39">TeamUser</h2><p data-sourcepos="3:1-3:389">Ce document décrit le modèle TeamUser, qui fonctionne comme une table pivot dans l'application.</p><h3 data-sourcepos="5:1-5:20">Champs du modèle</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique de l'association équipe-utilisateur
team_id | Foreign ID | Identifiant de l'équipe (clé étrangère vers la table teams)
user_id | Foreign ID | Identifiant de l'utilisateur (clé étrangère vers la table users)
role | String (nullable) | Rôle de l'utilisateur au sein de l'équipe (ex: "admin", "moderateur")

</div><div _ngcontent-ng-c326460363="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c326460363="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c326460363="" class="table-block"></div></table-block></div>
</div><p data-sourcepos="16:1-16:106"></p><h3 data-sourcepos="18:1-18:53">Relations</h3><ul data-sourcepos="20:1-21:0">
<li data-sourcepos="20:1-21:0"><code>users</code> (belongsToMany) : Un rôle d'équipe peut être associé à plusieurs utilisateurs (relation many-to-many avec le modèle <code>User</code>).</li>
</ul><p data-sourcepos="22:1-22:156"></p><!--EndFragment-->
</body>
</html>