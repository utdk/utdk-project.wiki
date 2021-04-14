The `.gitignore` file in this repository is the standard method using Git version control to [specify intentionally untracked files to ignore](https://git-scm.com/docs/gitignore).

It is designed so that, except for uncommon scenarios, **you should never need to change the directives in the file**.

It is also designed around specific ways of scaffolding a Drupal site, based on best practices established in the Drupal community. This page summarizes aspects of that design, so that developers know if and when they might need to modify the `.gitignore`.

### Topics
- [The site root uses the `/web/` directory](#the-site-root-uses-the-web-directory)
- [Both `/contrib/` and `/custom/` directories are ignored](#both-contrib-and-custom-directories-are-ignored)
- [Scaffolded files are ignored](#scaffolded-files-are-ignored)
- [Items intentionally not ignored](#items-intentionally-not-ignored)

### The site root uses the `/web/` directory
This approach is currently the most common practice for Drupal sites (https://pantheon.io/docs/nested-docroot, https://github.com/symfony/symfony-standard, and https://github.com/drupal-composer/drupal-project/blob/9.x/composer.json).

This behavior is determined by two directives in your `composer.json` file, the [scaffolding setting](wiki/Anatomy-of-the-composer.json-file#web-root-web) and the [installer paths settings](wiki/Anatomy-of-the-composer.json-file#composerinstallers-installer-paths). The `.gitignore` directives must therefore reflect this, which is why most paths in the file start with `/web/`.

### Both `/contrib/` and `/custom/` directories are ignored
The default `.gitignore` includes this series of directives:

```
/web/modules/contrib/
/web/themes/contrib/
/web/profiles/contrib/
/web/modules/custom/
/web/themes/custom/
/web/profiles/custom/
```

Code that is installed to any of these directories will be ignored by version control. The `/contrib/` paths are probably intuitive: contributed modules shouldn't need to be committed to the codebase. The `/custom/` paths, however, are a newer practice that may be counterintuitive. Quoting from Pantheon:

> When a development team creates one or more custom modules that
> are intended for use on more than one site, the typical strategy
> is to register them in Packagist and give them the type
> `drupal-custom-module` instead of `drupal-module`. This will cause
> Composer to install them to the directory `modules/custom`.

In other words, the `/custom/` directories are also reserved for packages that should not be directly versioned in an individual site's codebase.

Custom code that is specific to an individual site should follow the convention of being placed in a directory labelled after a site identifier. For example, a website on faculty seminars could use the site identifier `faculty_seminars`, and would place custom modules, themes, or profiles in the following, which would not be ignored:

```
/web/modules/faculty_seminars/
/web/themes/faculty_seminars/
/web/profiles/faculty_seminars/
```

## Scaffolded files are ignored
This project setup uses Drupal's [core-composer-scaffold](https://github.com/drupal/core-composer-scaffold) plugin as a way to retrieve individual files, such as the site `index.php` file, which should not be customized by sites. As such, they also should not be under version control on individual sites. The UT Drupal Kit kernel scaffolds a series of favicons, which are ignored:

```
/web/android-chrome-192x192.png
/web/android-chrome-512x512.png
/web/apple-touch-icon.png
/web/browserconfig.xml
/web/favicon-32x32.png
/web/favicon-48x48.png
/web/favicon.ico
/web/mstile-150x150.png
/web/safari-pinned-tab.svg
/web/site.webmanifest
```

Developers who want to override the default favicons may remove these ignores, replace the files, and commit those replacements to their individual codebase. They will not be overwritten by the upstream subsequently. 

## Items intentionally not ignored
1. We do **not** ignore the `.docksal` directory or the `.lando` file so that developers using these local development tools may commit site-specific directives to the codebase.