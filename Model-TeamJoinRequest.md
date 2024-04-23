<html><body>
<!--StartFragment--><h2 data-sourcepos="1:1-1:59">TeamJoinRequest</h2><p data-sourcepos="3:1-3:184">Ce document décrit le modèle TeamJoinRequest, utilisé pour gérer les requêtes des utilisateurs souhaitant rejoindre une équipe.</p><h3 data-sourcepos="5:1-5:20">Champs du modèle</h3><div class="horizontal-scroll-wrapper">
<div class="table-block-component">

Champ | Type | Description
-- | -- | --
id | Auto-incrémenté | Identifiant unique de la demande d'adhésion
user_id | Foreign ID | Identifiant de l'utilisateur qui souhaite rejoindre l'équipe (clé étrangère vers la table users)
team_id | Foreign ID | Identifiant de l'équipe que l'utilisateur souhaite rejoindre (clé étrangère vers la table teams)


</div><div _ngcontent-ng-c3940957930="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"></div></div></table-block></div></div><div class="horizontal-scroll-wrapper"><div class="table-block-component"><table-block _nghost-ng-c3940957930="" ng-version="0.0.0-PLACEHOLDER"><div _ngcontent-ng-c3940957930="" class="table-block"></div></table-block></div>
</div><p data-sourcepos="15:1-15:176"><strong>Remarque</strong>: Le modèle utilise la fonction <code>Jetstream::teamModel()</code> pour récupérer le modèle d'équipe approprié, assurant une compatibilité potentielle avec Laravel Jetstream.</p><h3 data-sourcepos="17:1-17:13">Relations</h3><ul data-sourcepos="19:1-20:0">
<li data-sourcepos="19:1-20:0"><code>team</code> (belongsTo) : Une 
demande d'adhésion est associée à une unique équipe (relation 
one-to-many avec le modèle d'équipe, tel que défini par <code>Jetstream::teamModel()</code>).</li>
</ul><!--EndFragment-->
</body>
</html>