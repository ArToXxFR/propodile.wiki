# Grade
<html><body>
<!--StartFragment--><p data-sourcepos="3:1-3:172">Ce document décrit le modèle <code>Grade</code> dans l'application. Il stocke les différentes classes des élèves (par exemple : Socle numérique 1, Bachelor, etc...) pouvant être associés aux utilisateurs.</p><h3 data-sourcepos="5:1-5:22">Champs de la table</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique du niveau
name | String (255 caractères) | Nom du niveau

</div><div _ngcontent-ng-c3940957930="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c3940957930="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c3940957930="" class="table-block"></div></table-block></div>
</div><h3 data-sourcepos="12:1-12:13">Relations</h3><ul data-sourcepos="14:1-15:0">
<li data-sourcepos="14:1-15:0"><code>users</code> (hasMany) : Un niveau peut être associé à plusieurs utilisateurs via une relation one-to-many.</li>
</ul><!--EndFragment-->
</body>
</html>