This repository serves a dual purpose as the upstream for UT Drupal Kit sites hosted on Pantheon as well as the starting point for generic UT Drupal Kit sites hosted elsewhere. Sites on Pantheon may use the provider's dashboard to create a site, and changes to this repository will automatically be available as upstream updates. Sites hosted elsewhere can retrieve this scaffolding by running `composer create-project utexas/utdk-project`; files directly contained in this repository are subsequently the responsibility of the developer for upkeep, as they cannot automatically retrieve changes made to this repository.

## Topics
- [Root composer.json](wiki/Root-composer.json)
- [Starting .gitignore directives](wiki/Starting-.gitignore-directives)
- [The settings.php approach](wiki/The-settings.php-approach)
- [Upstream configuration](wiki/Upstream-configuration)
- [Architectural decisions](#architectural-decisions)
- [Pantheon upstream notes](#pantheon-upstream-notes)

## Architectural decisions
1. When an architectural choice is determined to be subjective, we try to match the convention established by Pantheon's [drupal-project](https://github.com/pantheon-upstreams/drupal-project), and secondarily to Drupal core's [drupal-project](https://github.com/drupal-composer/drupal-project). If we have a reason to diverge from that convention, we document it.
1. We maintain a single template for both Pantheon and non-Pantheon sites. In practice, this means that non-Pantheon sites will start with some settings that are not relevant to their use; developers are expected/allowed to remove these pieces, per our documentation
1. We package this template as a Composer `project` so that generic sites could make use of the `create-project` command (see "type", below).
1. We make the UT Drupal Kit composer project template and each of our UT Drupal Kit elements available publicly via Packagist at https://packagist.org/packages/utexas/ . This decision was largely motivated by infrastructure limitations on Pantheon in 2021.


## Pantheon upstream notes
See Pantheon's full documentation at https://pantheon.io/docs/integrated-composer

### Pantheon requires a 'clean' first commit
For a Pantheon upstream to successfully provision the initial commit of a site, it must be designed so that a `composer install` adds only the `composer.lock` file as versionable code. Put another way, the Pantheon build validation logic could be described as 'Does git diff show no files changed (other than `composer.lock`)'? Therefore, stewards of the upstream should verify that no additional files would be added as versionable by running `git diff -- ':(exclude)composer.lock'`. 

In practice, this typically means that any files that will be added by Composer must also be included in the `.gitignore`. For example, we add a favicon package via `utdk_profile`, and we accordingly add these files to the `.gitignore`. Similarly, any modules/themes added by Composer have their installation path present in the `.gitignore`. 

