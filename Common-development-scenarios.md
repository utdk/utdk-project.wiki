This page provides step-by-step templates for common actions, such as creating an initial site, adding custom or contributed code, and modifying the starting point.

### Contents
- [Developer building a site on Pantheon](#developer-building-a-site-on-pantheon)
  * [Create a new site on Pantheon](#create-a-new-site-on-pantheon)
  * [Add all UTexas-provided add-ons](#add-all-utexas-provided-add-ons)
  * [Integrate Enterprise Login](#integrate-enterprise-login)
  * [Add contributed modules/themes](#add-contributed-modulesthemes)
  * [Apply a UT Drupal Kit upstream update via the Pantheon Dashboard](#apply-a-ut-drupal-kit-upstream-update-via-the-pantheon-dashboard)
  * [Update a contrib dependency without updating the Drupal Kit](#update-a-contrib-dependency-without-updating-the-drupal-kit)
  * [Modify root Composer configuration](#modify-root-composer-configuration)
  * [Add a shareable custom module/theme](#add-a-shareable-custom-moduletheme)
  * [Add a site-specific custom module/theme](#add-a-site-specific-custom-moduletheme)
- [Developer building a site on a generic platform](#developer-building-a-site-on-a-generic-platform)
  * [Locally scaffold and install a fully functional codebase](#locally-scaffold-and-install-a-fully-functional-codebase)
  * [Remove all Pantheon components from template and not have them reappear](#remove-all-pantheon-components-from-template-and-not-have-them-reappear)
  * [Change PHP version requirement](#change-php-version-requirement)

## Developer building a site on Pantheon 

### Create a new site on Pantheon
1. Sign in at https://dashboard.pantheon.io/login
1. Click "Create a new site"
1. Choose the "University of Texas at Austin" organization
1. Choose the "UT Drupal Kit 3" starting point
1. Once the site provisioning is complete, you may install the site by navigating to the site URL and installing via the UI.

### Add all UTexas-provided add-ons

From the project root, run:
```
composer require utexas/utprof
composer require utexas/utnews
composer require utexas/utevent
composer require utexas/pantheon_saml_integration
```

### Integrate Enterprise Login

1. `composer require utexas/pantheon_saml_integration`
1. Request integration from ITS (see https://drupalkit.its.utexas.edu/docs/getting_started/pantheon_setup.html#integrating-enterprise-authentication).
1. `drush en utexas_saml_auth_helper`
1. Go to `admin/config/people/simplesamlphp_auth`, check the `Activate authentication via SimpleSAMLphp` checkbox and save.

### Add contributed modules/themes via Composer

Composer supports different methodologies for managing updates to dependencies. For some dependencies, developers may want to update to the next significant version whenever they run the `composer update` command. For others, developers may want to set an exact version number and only update the version by explicitly changing the version requirement number. A full discussion of version requirement strategies can be found at https://getcomposer.org/doc/articles/versions.md#writing-version-constraints

Taking "Rest UI" as an example, assume the most recent stable release of the module is `1.20.0`. Running the following command will direct Composer to add the module with a [next significant release operator](https://getcomposer.org/doc/articles/versions.md#next-significant-release-operators), `^1`.

```
composer require drupal/restui
```

In contrast, if developers want to specify the [exact version constraint](https://getcomposer.org/doc/articles/versions.md#exact-version-constraint) `1.20.0`, the command would be:

```
composer require drupal/restui:1.20.0
```

### Apply a UT Drupal Kit upstream update via the Pantheon Dashboard

1. Sign in at https://dashboard.pantheon.io/login
1. Go to your site dashboard's `DEV` tab.
1. Click "Apply updates"

**Note: currently, this will apply upstream code updates as well as any available updates to other packages defined in the root `composer.json`.** 

### Update a contrib dependency without updating the Drupal Kit
**Note:** if you use Pantheon, the 1-click "Apply updates" button will simultaneously retrieve updates defined in your root `composer.json` as well as any updates to the Drupal Kit upstream. It is currently not possible via the Pantheon dashboard to only update site dependencies or upstream code.

Assume you have added the REST UI module to your code using a ["next significant release" operator](https://getcomposer.org/doc/articles/versions.md#next-significant-release-operators) such as `^1`. Assume that syntax initially installed version `1.20.0`. Now, say version `1.21.0` is released, and shortly thereafter `1.22.0`. You want to update to the latest release, but do not want to apply UT Drupal Kit updates or any other dependency updates. You can run the following command:

```
composer update drupal/restui
```

This will update your codebase to version `1.22.0` of REST UI while not updating any other dependencies. (If you had run the nonspecific `composer update` command, all available updates would be applied.)

Based on the [Kit's default .gitignore directives](https://github.austin.utexas.edu/eis1-wcs/utdk-project/wiki/Starting-.gitignore-directives), the only file under version control that would change would be the `composer.lock` file. Your deployment workflow might then consist of committing that changes to the `composer.lock` file and pushing it to your hosting environment, where your build process would install the updated version of REST UI.

### Modify root Composer configuration
The configuration provided in this repository's `composer.json` file is a sane starting point that many developers should never need to modify. Modifications will change the behavior of the site, so developers should fully understand the directives (see [Anatomy of the `composer.json` file](https://github.austin.utexas.edu/eis1-wcs/utdk-project/wiki/Anatomy-of-the-composer.json-file)).

The following commands can be made using the [Composer CLI `config` command](https://getcomposer.org/doc/03-cli.md#config):

Example 1: Add a repository endpoint

```
composer config repositories.asset-packagist composer https://asset-packagist.org
```

Example 2: Change the [PHP infrastructure version](https://getcomposer.org/doc/06-config.md#platform) to 7.3

```
composer config platform.php 7.3
```

### Add a shareable custom module/theme
In some cases, you may want to create code that you can use across multiple sites. For example, you might have an organization-specific Drupal theme that provides common styling for all your UT Drupal Kit sites.

The recommended way to achieve this is to host the project on https://packagist.org and retrieve it as you would any other Composer package.

In order to help distinguish this from other types of packages, you can use the [composer/installers](https://github.com/composer/installers) `type` key. Currently, that project provides the following list of types:

```
drupal-core
drupal-module
drupal-theme
drupal-library
drupal-profile
drupal-database-driver
drupal-drush
drupal-custom-theme
drupal-custom-module
drupal-custom-profile
drupal-drupal-multisite
drupal-console
drupal-console-language
drupal-config
```

By setting the `type` to `drupal-custom-theme` for your custom theme that will be shared across multiple sites, when you retrieve it via Packagist, it will be installed in `web/themes/custom`, rather than `web/themes/contrib`. 

1. Create a custom Drupal theme as you normally would
1. Add a `composer.json` file using `composer init` in the theme directory.
1. During the prompt for `Package name (<vendor>/<name>):`, use a vendor that represents your organization, and a name that represents the project (the vendor name must not already be in use on https://packagist.org). For example, if your organization is the School of Whimsy, you could use the vendor `sow`, and the name `sow_theme`, resulting in `sow/sow_theme`.
1. During the prompt for `Package Type (e.g. library, project, metapackage, composer-plugin) []:`, enter `drupal-custom-theme`
1. Host your theme on a publicly available Git repository service such at Github, Gitlab, or Bitbucket.
1. Submit your theme as a composer project on Packagist.org


### Add a site-specific custom module/theme
We follow a relatively new convention for organizing a Drupal codebase related to the location of modules, themes, and profiles. The pattern is:

* Contributed projects from drupal.org are located in `modules/contrib`, `themes/contrib`, and `profiles/contrib`
* Custom projects hosted via Composer go in `modules/custom`, `themes/custom`, and `profiles/custom`
* Custom project specific to the site are located in `modules/<site-namespace>`, `themes/<site-namespace>`, `profiles/<site-namespace>`

For developers using Git for version control, this pattern is enforced by directives in the [default `.gitignore`](wiki/Starting-.gitignore-directives#both-contrib-and-custom-directories-are-ignored). If you try to add a custom module in `modules/custom`, for example, it will not show as versionable code.

Instead, taking the example of adding a custom module to a site:
1. Define a machine-friendly site namespace. For a site for the University's School of Whimsy, the namespace could be simply `sow`.
1. Using this namespace, create a directory at `web/modules/sow`.
1. Let's say you're creating a custom Drupal module for data reporting. Using the site namespace as a prefix, your module machine name might be `sow_reporting`, which would be located in the directory `web/modules/sow/sow_reporting`.


## Developer building a site on a generic platform

### Locally scaffold and install a fully functional codebase
Start with the generic setup:
```
composer create-project utexas/utdk-project --no-interaction
cd utdk-project
(cd upstream-configuration && composer require utexas/utdk_profile:^3 --no-update)
```

Without specified local tooling:
1. Use the local web environment tooling of your choice to provide a web host and database connection
1. Go to http://mysite.docksal and install via the UI

With Docksal:
```
composer require utexas/utdk_localdev
fin init && fin init-site --wcs
```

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
