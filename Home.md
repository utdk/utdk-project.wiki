This repository serves a dual purpose as the upstream for UT Drupal Kit sites hosted on Pantheon as well as the starting point for generic UT Drupal Kit sites hosted elsewhere. Sites on Pantheon may use the provider's dashboard to create a site, and changes to this repository will automatically be available as upstream updates. Sites hosted elsewhere can retrieve this scaffolding by running `composer create-project utexas/utdk-project`; files directly contained in this repository are subsequently the responsibility of the developer for upkeep, as they cannot automatically retrieve changes made to this repository.

## Architectural decisions related to this repository

### "name": "utexas/utdk-project"
This is a placeholder, and is nonfunctional in the codebase. Individual sites may change this for identification purposes. SaaS-type sites don't need to change this

### "version" key
No version key is provided in the root-level `composer.json` file, as this file should reflect the state of the individual site, not the upstream. See the `version` key, below, contained in the `upstream-configuration` directory.

### "type": "project"
Defining this repository as a project makes it available for use with the `composer create-project` syntax. See https://getcomposer.org/doc/03-cli.md#create-project

### "license": ["GPL-2.0-or-later"]
The GPL-2.0-or-later license is used to be compliant with Drupal Association licensing. See https://www.drupal.org/about/licensing