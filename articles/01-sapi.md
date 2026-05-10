---
title: "Derrière le framework #1 : La SAPI"
date: 2026-05-10
tags: [php, symfony, sapi]
---

# Derrière le framework #1 : La SAPI

J'utilise Symfony depuis quelques années. Et récemment, je me suis rendu compte que je ne savais pas toujours ce qui se passe réellement.

J'en profite donc pour partager ce que j'apprends avec vous.

---

Vous avez déjà regardé Spider-Man: No Way Home ? Trois Spider-Man, même personnage, univers différents. Au fond c'est le même Peter Parker mais les règles changent selon le contexte. PHP, c'est exactement ça.

Le même interpréteur peut tourner dans un terminal, derrière Nginx ou dans Apache. Et c'est la **SAPI** (Server API) qui lui dit dans quel univers il se trouve.

Si j'utilise `php bin/console`, ce n'est pas le même contexte que quand Nginx reçoit une requête HTTP. Techniquement c'est le même binaire, mais la SAPI active est différente et avec elle, la configuration, les limites mémoire, les extensions.

```php
echo PHP_SAPI;
// "cli" dans le terminal                                    
// "fpm-fcgi" derrière Nginx
```

SAPI, c'est la première chose qui est lue par PHP, avant même le code.
