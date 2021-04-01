This repository serves a dual purpose as the upstream for UT Drupal Kit sites hosted on Pantheon as well as the starting point for generic UT Drupal Kit sites hosted elsewhere. Sites on Pantheon may use the provider's dashboard to create a site, and changes to this repository will automatically be available as upstream updates.

Sites hosted elsewhere can retrieve this scaffolding by running `composer create-project utexas/utdk-project`; files directly contained in this repository are subsequently the responsibility of the developer for upkeep, as they cannot automatically retrieve changes made to this repository.

## Topics
- [Architecture decisions](wiki/Architecture-decisions)
- [Comprehensive test scenarios](wiki/Comprehensive-test-scenarios)
- [Root composer.json](wiki/Root-composer.json)
- [Starting .gitignore directives](wiki/Starting-.gitignore-directives)
- [The settings.php approach](wiki/The-settings.php-approach)
- [Upstream configuration](wiki/Upstream-configuration)
- [Pantheon upstream notes](#pantheon-upstream-notes)

## Pantheon upstream notes
See Pantheon's full documentation at https://pantheon.io/docs/integrated-composer

### Pantheon requires a 'clean' first commit
For a Pantheon upstream to successfully provision the initial commit of a site, it must be designed so that a `composer install` adds only the `composer.lock` file as versionable code. Put another way, the Pantheon build validation logic could be described as 'Does git diff show no files changed (other than `composer.lock`)'? Therefore, stewards of the upstream should verify that no additional files would be added as versionable by running `git diff -- ':(exclude)composer.lock'`. 

In practice, this typically means that any files that will be added by Composer must also be included in the `.gitignore`. For example, we add a favicon package via `utdk_profile`, and we accordingly add these files to the `.gitignore`. Similarly, any modules/themes added by Composer have their installation path present in the `.gitignore`. 

## Testing
**@rh34438 is looking at this requirement: "Add non-UTexas dependencies (such as a Drupal contributed module) via Composer commands"**

Testing steps:
* git clone git@github.austin.utexas.edu:eis1-wcs/utdk-project.git && cd utdk-project
* composer require drupal/feed_block:1.1.0
* Cloned the UTDK3-project repo

Noted: in web/sites/default only settings.php
ran composer require drupal/feed_block:1.1.0 in root

Now web has new directories: core, modules w/contrib (were feed_block is), profiles like you’d expect (profiles/contrib/utexas…), sites (w/ default and default.services…, and settings.pantheon.php, example…), themes (with contrib…), numerous other files- looks like a normal regular installation

git status shows composer.json (in root) has changed and composer.lock file is new untracked 
The require section now has "drupal/feed_block": "1.1.0",

**@rh34438 is looking at: "Add all UTexas-provided add-ons to a site via Composer commands on the command line"**

After running the following commands I can verify, the add-ons have been added:
* composer create-project utexas/utdk-project --stability=dev --remove-vcs && cd utdk-project
* composer require utexas/utdk_localdev
* fin init && fin init-site --wcs
* composer require utexas/utprof:dev-develop
* composer require utexas/utevent:dev-develop
* composer require utexas/utnews:dev-develop

The add-ons are in the `/web/modules/contrib/` directory and are "gitignored"

**@rh34438 is looking at: Add custom code (theme, module, library) and version it in the codebase without changing the default gitignore**

`composer create-project utexas/utdk-project --stability=dev --remove-vcs && cd utdk-project`

For custom module:
Added folders under web/ (modules/testsite/testmodule)
Added a file under /testmodule named test-module-file.txt
On testmodule I ran `git init`
`git status`
`git add .`
`git commit -m “Add test-module-file.txt`

For custom theme:
Added folders under web/ (themes/testsite/testtheme)
Added a file under /testtheme named test-theme-file.txt
On testheme I ran `git init`
`git status`
`git add .`
`git commit -m “Add test-theme-file.txt`

For custom library:
Added folders under web/ (libraries/testsite/testlibrary)
Added a file under testlibrary named test-library-file.txt
On testlibrary I ran `git init`
`git status`
`git add .`
`git commit -m “Add test-library-file.txt`

No changes to .gitignore