This page provides step-by-step templates for common actions, such as creating an initial site, adding custom or contributed code, and modifying the starting point.

### Contents
- [Developer building a site on Pantheon](#developer-building-a-site-on-pantheon)
  * [Add all UTexas-provided add-ons to a site via Composer commands on the command line](#add-all-utexas-provided-add-ons-to-a-site-via-composer-commands-on-the-command-line)
  * [Integrate Enterprise Login via UTexas provided tools](#integrate-enterprise-login-via-utexas-provided-tools)
  * [Add non-UTexas dependencies (such as a Drupal contributed module) via Composer commands](#add-non-utexas-dependencies--such-as-a-drupal-contributed-module--via-composer-commands)
  * [Apply a UT Drupal Kit upstream update via the Pantheon Dashboard](#apply-a-ut-drupal-kit-upstream-update-via-the-pantheon-dashboard)
  * [Apply an update to a root-level dependency I added, via the Pantheon dashboard, separate from updating the UT Drupal Kit, even with a pending Kit update](#apply-an-update-to-a-root-level-dependency-i-added--via-the-pantheon-dashboard--separate-from-updating-the-ut-drupal-kit--even-with-a-pending-kit-update)
  * [Modify root-level Composer configuration settings](#modify-root-level-composer-configuration-settings)
  * [Add custom code (theme, module, library) and version it in the codebase without changing the default gitignore](#add-custom-code--theme--module--library--and-version-it-in-the-codebase-without-changing-the-default-gitignore)
  * [Add Composer components of type "drupal-custom-module" and "drupal-custom-theme"](#add-composer-components-of-type-drupal-custom-module-and-drupal-custom-theme)
- [Developer building a site on a Generic platform](#developer-building-a-site-on-a-generic-platform)
  * [Locally scaffold and install a fully functional codebase](#locally-scaffold-and-install-a-fully-functional-codebase)
  * [Remove all Pantheon components from template and not have them reappear](#remove-all-pantheon-components-from-template-and-not-have-them-reappear)
  * [Change PHP version requirement](#change-php-version-requirement)
- [WCMS Steward](#wcms-steward)
  * [Migrate an existing UTDK3 site to Integrated Composer](#migrate-an-existing-utdk3-site-to-integrated-composer)
  * [Make a change to pantheon.upstream.yml and settings.php and have it available to all Pantheon sites](#make-a-change-to-pantheonupstreamyml-and-settingsphp-and-have-it-available-to-all-pantheon-sites)
  * [Add arbitrary scaffolding files that are not currently defined in the root-level composer.json file](#add-arbitrary-scaffolding-files-that-are-not-currently-defined-in-the-root-level-composerjson-file)
  * [Apply patches to Composer-based assets via composer-patches](#apply-patches-to-composer-based-assets-via-composer-patches)

## Developer building a site on Pantheon 

### Create a new site on Pantheon
1. Sign in at https://pantheon.io
1. Click "Create a new site"
1. Choose the "University of Texas at Austin" organization
1. Choose the "UT Drupal Kit 3" starting point
1. Once the site provisioning is complete, you may install the site by navigating to the site URL and installing via the UI.

### Add all UTexas-provided add-ons to a site via Composer commands on the command line

From the project root, run:
```
composer require utexas/utprof --no-update
composer require utexas/utnews --no-update
composer require utexas/utevent --no-update
composer require utexas/pantheon_saml_integration --no-update
composer update
```

### Integrate Enterprise Login via UTexas provided tools

1. `composer require utexas/pantheon_saml_integration`
1. Request integration from ITS (see https://drupalkit.its.utexas.edu/docs/getting_started/pantheon_setup.html#integrating-enterprise-authentication).
1. `drush en utexas_saml_auth_helper`
1. Go to `admin/config/people/simplesamlphp_auth`, check the `Activate authentication via SimpleSAMLphp` checkbox and save the change.

### Add non-UTexas dependencies (such as a Drupal contributed module) via Composer commands

```
composer require drupal/views_data_export
```

### Apply a UT Drupal Kit upstream update via the Pantheon Dashboard

1. Sign in at https://pantheon.io
1. Go to your site dashboard's `DEV` tab.
1. Click "Apply updates"

**Note: currently, this will apply upstream code updates as well as any available updates to other packages defined in the root `composer.json`. 

### Apply an update to a root-level dependency I added, via the Pantheon dashboard, separate from updating the UT Drupal Kit, even with a pending Kit update
This is currently not possible via the Dashboard, as confirmed by Pantheon. To accomplish this, you must currently use Composer locally and push your own `composer.lock` file up if you want to upgrade just some components.

### Modify root-level Composer configuration settings
Example 1: Add a repository endpoint

```
composer config repositories.asset-packagist composer https://asset-packagist.org
```

Example 2: Override staring point configuration

```
composer config optimize-autoloader false
```


### Add custom code (theme, module, library) and version it in the codebase without changing the default .gitignore



### Add Composer components of type "drupal-custom-module" and "drupal-custom-theme"
(We made the decision to install our ITS-provided modules, themes, and profiles as "custom" code. Therefore, steps to verify this are...)
```
composer create-project utexas/utdk-project --stability=dev --remove-vcs --no-install && cd utdk-project
composer require utexas/utprof:dev-develop
```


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