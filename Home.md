This repository serves a dual purpose as the upstream for UT Drupal Kit sites hosted on Pantheon as well as the starting point for generic UT Drupal Kit sites hosted elsewhere. Sites on Pantheon may use the provider's dashboard to create a site, and changes to this repository will automatically be available as upstream updates. Sites hosted elsewhere can retrieve this scaffolding by running `composer create-project utexas/utdk-project`; files directly contained in this repository are subsequently the responsibility of the developer for upkeep, as they cannot automatically retrieve changes made to this repository.

- [Pantheon upstream notes](#pantheon-upstream-notes)
  * [Pantheon requires a 'clean' first commit](#pantheon-requires-a--clean--first-commit)
- [Root-level composer.json](#root-level-composerjson)
  * ["name": "utexas/utdk-project"](#-name----utexas-utdk-project-)
  * ["version:" ""](#-version-----)
  * ["type": "project"](#-type----project-)
  * ["license": ["GPL-2.0-or-later"]](#-license-----gpl-20-or-later--)
  * ["repositories"](#-repositories-)
  * ["require"](#-require-)
  * ["conflict"](#-conflict-)
  * ["minimum-stability": "dev"](#-minimum-stability----dev-)
  * ["enable-patching": true](#-enable-patching---true)
  * [Core Composer Scaffold](#core-composer-scaffold)
    + ["allowed-packages"](#-allowed-packages-)
    + ["web-root": "./web"](#-web-root-----web-)
  * ["file-mapping"](#-file-mapping-)
  * [composer/installers "installer-paths"](#composer-installers--installer-paths-)
  * ["optimize-autoloader": true,](#-optimize-autoloader---true-)
  * ["preferred-install": "dist"](#-preferred-install----dist-)
  * [Platform "php": "7.4"](#platform--php----74-)
  * ["process-timeout": 0](#-process-timeout---0)
  * ["sort-packages": true](#-sort-packages---true)
  * [require-dev "drush/drush": "^10"](#require-dev--drush-drush-----10-)

## Pantheon upstream notes
See Pantheon's full documentation at https://pantheon.io/docs/integrated-composer

### Pantheon requires a 'clean' first commit
For a Pantheon upstream to successfully provision the initial commit of a site, it must be designed so that a `composer install` adds only the `composer.lock` file as versionable code. Put another way, the Pantheon build validation logic could be described as 'Does git diff show no files changed (other than `composer.lock`)'? Therefore, stewards of the upstream should verify that no additional files would be added as versionable by running `git diff -- ':(exclude)composer.lock'`. 

In practice, this typically means that any files that will be added by Composer must also be included in the `.gitignore`. For example, we add a favicon package via `utdk_profile`, and we accordingly add these files to the `.gitignore`. Similarly, any modules/themes added by Composer have their installation path present in the `.gitignore`. 

## Root-level composer.json

### "name": "utexas/utdk-project"
This is a placeholder, and is nonfunctional in the codebase. Individual sites may change this for identification purposes. SaaS-type sites don't need to change this

### "version:" ""
No version key is provided in the root-level `composer.json` file, as this file should reflect the state of the individual site, not the upstream. See the `version` key, below, contained in the `upstream-configuration` directory.

### "type": "project"
Defining this repository as a project makes it available for use with the `composer create-project` syntax. See https://getcomposer.org/doc/03-cli.md#create-project

### "license": ["GPL-2.0-or-later"]
The GPL-2.0-or-later license is used to be compliant with Drupal Association licensing. See https://www.drupal.org/about/licensing

### "repositories"
1. The `repositories` key includes a reference to https://packages.drupal.org/8, which is Drupal's Packagist endpoint for core and contributed projects. See https://www.drupal.org/docs/develop/using-composer/using-packagesdrupalorg
1. The `repositories` key includes a reference to `upstream-configuration` as a [local repository](https://getcomposer.org/doc/05-repositories.md#path). Its contents are located in this repository, in the `upstream-configuration` directory. That `composer.json` contains the main references to the UT Drupal Kit kernel. See more below.
1. Individual sites are allowed to add more repository references, if needed.

### "require"
The initial `composer.json` for a site contains a single Composer requirement, "utexas/upstream-configuration": "*". This is a local repository that contains the main references to the UT Drupal Kit kernel. See more below. The asterisk means that any available version or branch is allowed; it does throw a warning when running `composer validate`, but follows the [pattern provided by Pantheon](https://github.com/pantheon-systems/drupal-project/blob/default/composer.json).

### "conflict"
This key can be used by developers to indicate incompatibility with certain versions of a package. See https://getcomposer.org/doc/04-schema.md#conflict . This key includes `"drupal/drupal": "*"` to establish that this repository has no conflicts with Drupal packages. 

### "minimum-stability": "dev"
We follow patterns provided by Pantheon and Drupal here. This setting effectively means that sites can require packages that are not yet marked as "stable". This includes branches as well as tags with `alpha`, `beta`, and `rc` parameters.

### "enable-patching": true
This configuration is required so that required dependencies may, themselves, leverage `composer-patches` and apply patches to other packages. Currently, we apply patches via `utexas/utdk_profile`.

### Core Composer Scaffold

#### "allowed-packages"
This configuration key relates to Drupal's [Core Composer Scaffold](https://github.com/drupal/core-composer-scaffold), a Composer plugin that facilitates adding files such as the `index.php`, `.htaccess` and `settings.php` to the codebase. These files are typically included in the `.gitignore` file, as they are considered parts of the site build that should not be directly manipulated at the site level. In other words, they are like individual files or directories that have the same Composer relationship to the codebase as a package added as a requirement.

We include the following allowed packages:

- `"pantheon-systems/drupal-integrations"` -- adds Pantheon bits, like the `settings.pantheon.php` file
- `utexas/utdk_profile"` -- adds favicons, as well as a `settings.php` file, if none exists
- `utexas/upstream-configuration` -- does not currently add files on its own, but is included here so that it can delegate scaffolding permission to other packages in the future.

#### "web-root": "./web"
This is a Drupal Scaffold-specific metadata key that can be referenced in the file mapping (below). See more at https://github.com/drupal/core-composer-scaffold#defining-project-locations

### "file-mapping"
This tells scaffolding files where to be located. Other projects that leverage Core Composer Scaffold may also define file mapping, as we do in `utexas/utdk_profile`. See more at https://github.com/drupal/core-composer-scaffold#defining-scaffold-files

Since we provide scaffolding in our own packages, which presume a `web/` docroot as well, developers who want to use a different docroot would need to manually add new f`ile-mapping`s to overwrite the ones our packages ship. For example, `utexas/utdk_profile`'s `composer.json` includes `file-mapping` settings that would place the favicon files in the `web/` docroot. Developers would need to copy all of those file mappings into their root-level `composer.json` and override the location.

### composer/installers "installer-paths"
Composer provides a plugin, `composer/installers`, which allows sites to define where in the project composer packages should be placed. Our default definitions match the convention established in https://github.com/drupal-composer/drupal-project . This convention establishes that the site will use a `web/` document root. Developers can technically change this, but would need to do so in conjunction with changes to the Core Composer Scaffold location (see above).

### "optimize-autoloader": true,
This is a relatively low-impact inclusion. See https://getcomposer.org/doc/articles/autoloader-optimization.md

### "preferred-install": "dist"
This is a relatively low-impact inclusion. See https://getcomposer.org/doc/03-cli.md#install-i

### Platform "php": "7.4"
This PHP setting is different from setting a PHP minimum version requirement (which we do in upstream-configuration, and which other Composer packages do). It makes the installation act as if the local system is running the specified PHP version, rather than the version it actually has installed. Please read https://getcomposer.org/doc/06-config.md#platform

### "process-timeout": 0
This is a relatively low-impact inclusion. See https://getcomposer.org/doc/06-config.md#process-timeout

### "sort-packages": true
This is a relatively low-impact inclusion. See https://getcomposer.org/doc/06-config.md#sort-packages

### require-dev "drush/drush": "^10"
In contrast to Pantheon's composer project template, which includes `drush` as a regular requirement, we have moved this to `require-dev` so that it can be excluded with the `--no-dev` parameter. Developers who do not use Drush could remove this without any ill effects. We include it in our template so that contracts sites that we manage and which we expect to use Drush locally will have it available.