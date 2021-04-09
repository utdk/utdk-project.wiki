The `.gitignore` file in this repository is the standard method using Git version control to [specify intentionally untracked files to ignore](https://git-scm.com/docs/gitignore).

It is designed so that, excepting rare circumstances, **you should never need to change the directives in the file**.

It is also designed around specific ways of scaffolding a Drupal site, based on best practices established in the Drupal community. This page summarizes aspects of that design, so that developers know if and when they might need to modify the `.gitignore`.

### The site uses the `/web/` directory as the site root
This approach is currently the most common practice for Drupal sites (https://pantheon.io/docs/nested-docroot, https://github.com/symfony/symfony-standard, and https://github.com/drupal-composer/drupal-project/blob/9.x/composer.json).

This behavior is determined by two directives in your `composer.json` file, the [scaffolding setting](wiki/Anatomy-of-the-composer.json-file#web-root-web) and the [installer paths settings](wiki/Anatomy-of-the-composer.json-file#composerinstallers-installer-paths). The `.gitignore` directives must therefore reflect this, which is why most paths in the file start with `/web/`.

###