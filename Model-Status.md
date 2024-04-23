<html><body>
<!--StartFragment--><h2 data-sourcepos="1:1-1:25">Statut</h2><p data-sourcepos="3:1-3:118">Ce document décrit le modèle <code>Statut</code> (Status) de l'application, utilisé pour catégoriser les statuts des projets.</p><h3 data-sourcepos="5:1-5:20">Champs du modèle</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique du statut
name | String (55 caractères) | Nom du statut

</div><div _ngcontent-ng-c3940957930="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c3940957930="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c3940957930="" class="table-block"></div></table-block></div>
</div><h3 data-sourcepos="12:1-12:13">Relations</h3><ul data-sourcepos="14:1-15:0">
<li data-sourcepos="14:1-15:0"><code>projects</code> (hasMany) : Un statut peut être associé à plusieurs projets (relation one-to-many avec le modèle <code>Project</code>).</li>
</ul><!--EndFragment-->
</body>
</html>