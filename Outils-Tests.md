Pour lancer les tests, il y a deux méthodes possibles :

Première méthode :

```bash
php artisan test
```

Cette commande affichera lancera un à un les tests unitaires et affichera en cas d'erreurs

Deuxième méthode

```bash
./vendor/bin/phpunit --coverage-html documents/
```

Cette commande va permettre de lancer tous les tests unitaire en mode couverture et ensuite faire un rapport détaillé sous forme de page html, stocké dans le dossier `./documents/index.html`