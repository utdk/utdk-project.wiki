This repository serves a dual purpose as the upstream for [UT Drupal Kit](https://drupalkit.its.utexas.edu/docs/) sites hosted on Pantheon as well as the starting point for generic UT Drupal Kit sites hosted elsewhere.

Full documentation of the UT Drupal Kit itself is at https://drupalkit.its.utexas.edu/docs/

The pages contained in this wiki summarize the design and intended use for this repository.

## Topics
- [Architecture decisions](wiki/Architecture-decisions)
- [Anatomy of the root `composer.json`](wiki/Anatomy-of-the-composer.json-file)
- [Steps for common development actions](wiki/Steps-for-common-development-actions)
- [Starting `.gitignore` directives](wiki/Starting-.gitignore-directives)
- [The `settings.php` approach](wiki/The-settings.php-approach)
- [Upstream configuration](wiki/Upstream-configuration)
- [Pantheon upstream notes](wiki/Pantheon-Upstream-notes)


The following visualization demonstrates how a typical Drupal Kit site will define top-level dependencies in the root `composer.json`, resulting in a nested tree of those dependencies’ dependencies. Click visualization for more detail.

[![Visualization of Composer dependencies](https://drupalkit-test.its.utexas.edu/docs/_images/composer-dependencies.png)](https://drupalkit-test.its.utexas.edu/docs/dependencies/)
