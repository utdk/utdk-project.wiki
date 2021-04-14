This repository serves the code used in the UT Drupal Kit 3 upstream on Pantheon. See Pantheon's full documentation about upstreams at https://pantheon.io/docs/integrated-composer

### Pantheon requires a 'clean' first commit
For a Pantheon upstream to successfully provision the initial commit of a site, it must be designed so that a `composer install` adds only the `composer.lock` file as versionable code. Put another way, the Pantheon build validation logic could be described as 'Does git diff show no files changed (other than `composer.lock`)'? 

Stewards of the upstream can verify that no additional files would be added as versionable by running and confirming there are no additional files added/changed:

```
git diff -- ':(exclude)composer.lock'
``` 

In practice, this typically means that any files that will be added by Composer must also be included in the `.gitignore`. For example, we add a favicon package via `utdk_profile`, and we accordingly add these files to the `.gitignore`. Similarly, any modules/themes added by Composer have their installation path present in the `.gitignore`. 
