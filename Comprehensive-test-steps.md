This document includes steps for testing based on scenarios identified in https://docs.google.com/spreadsheets/d/1Bz3I8ruuuq2uaMciUClSJyVJ2wQfX3KuDBmCDUys7Vg/edit#gid=0

## Developer building a site on Pantheon 

### Add all UTexas-provided add-ons to a site via Composer commands on the command line

### Integrate Enterprise Login via UTexas provided tools

### Add non-UTexas dependencies (such as a Drupal contributed module) via Composer commands

### Apply a UT Drupal Kit upstream update via the Pantheon Dashboard

### Apply an update to a root-level dependency I added, via the Pantheon dashboard, separate from updating the UT Drupal Kit, even with a pending Kit update

### Modify root-level Composer configuration settings

### Version custom code (theme, module, library) and version it in the codebase without changing the default gitignore

### Add Composer components of type "drupal-custom-module" and "drupal-custom-theme"


## Developer building a site on a Generic platform

### Locally scaffold and install a fully functional codebase
(With Docksal):

```
composer create-project utexas/utdk-project mysite --stability=dev --remove-vcs
composer require utexas/utdk_localdev
fin init && fin init-site --wcs
```

(Without specified local tooling)

1. Run `composer create-project utexas/utdk-project mysite --stability=dev --remove-vcs`
1. Use the local web environment tooling of your choice to provide a web host and database connection
1. Go to http://mysite.docksal and install via the UI

### Remove all Pantheon components from template and not have them reappear

Directly after creating your initial project with `composer create-project utexas/utdk-project`:

```
rm pantheon.upstream.yml
rm web/sites/default/default.services.pantheon.preproduction.yml
rm web/sites/default/settings.pantheon.php
(cd upstream-configuration && composer remove pantheon-systems/drupal-integrations --no-update)
composer config --json extra.drupal-scaffold.allowed-packages '["utexas/utdk_profile"]'
composer config --json extra.drupal-scaffold.file-mapping '{"[project-root]/.editorconfig": false, "[project-root]/.gitattributes": false}'
composer config --json extra.installer-paths '{"web/core": ["type:drupal-core"], "web/libraries/{$name}": ["type:drupal-library"], "web/modules/contrib/{$name}": ["type:drupal-module"], "web/profiles/contrib/{$name}": ["type:drupal-profile"], "web/themes/contrib/{$name}": ["type:drupal-theme"], "drush/Commands/contrib/{$name}": ["type:drupal-drush"], ".docksal": ["type:utexas-development"]}'
composer update
```

### Change PHP version requirement

## WCMS Steward

### Migrate an existing UTDK3 site to Integrated Composer
### Make a change to pantheon.upstream.yml and settings.php and have it available to all Pantheon sites
### Add arbitrary scaffolding files that are not currently defined in the root-level composer.json file
### Apply patches to Composer-based assets via composer-patches