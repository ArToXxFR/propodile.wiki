<html><body>
<!--StartFragment--><h2 data-sourcepos="1:1-1:25">Tag</h2><p data-sourcepos="3:1-3:117">Ce document décrit le modèle <code>Tag</code> (Tag) de l'application, permettant d'associer des mots-clés aux projets.</p><h3 data-sourcepos="5:1-5:20">Champs du modèle</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique de l'étiquette
name | String (50 caractères) | Nom de l'étiquette (requis)
project_id | Foreign ID | Identifiant du projet associé à l'étiquette (clé étrangère vers la table projects)

</div><div _ngcontent-ng-c3940957930="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c3940957930="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c3940957930="" class="table-block"></div></table-block></div>
</div><h3 data-sourcepos="15:1-15:13">Relations</h3><ul data-sourcepos="17:1-18:0">
<li data-sourcepos="17:1-18:0"><code>project</code> (belongsTo) : Une étiquette appartient à un unique projet (relation one-to-many avec le modèle <code>Project</code>).</li>
</ul><!--EndFragment-->
</body>
</html>