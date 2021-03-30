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
- @rh34438 is looking at this requirement: "Add non-UTexas dependencies (such as a Drupal contributed module) via Composer commands"
- @lar3597 is looking at: "Integrate Enterprise Login via UTexas provided tools"