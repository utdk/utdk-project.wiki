This project template uses a local directory, `upstream-configuration/`, to house elements that assemble the UT Drupal Kit kernel and scaffolding. This directory functions as a mini-Composer package of its own, using the syntax described in https://getcomposer.org/doc/05-repositories.md#path .

Separating the elements that make up the UT Drupal Kit kernel into a sub-package with its own `composer.json` has the advantage of keeping configuration out of the root level `composer.json`, which is controlled by an individual site. The contents of the `upstream-configuration/` directory should not be directly modified unless ITS provides specific update instructions in our [release notes](https://drupalkit.its.utexas.edu/docs/releases/index.html).

Instead, if sites do need to modify/override the directives in `upstream-configuration`, they should do so with configuration in their root level `composer.json` (examples given in [Modify root-level Composer configuration](https://github.austin.utexas.edu/eis1-wcs/utdk-project/wiki/Steps-for-common-development-actions#modify-root-level-composer-configuration-settings)).

The following visualization demonstrates how a typical Drupal Kit site will define top-level dependencies in the root `composer.json`, and how the `upstream-configuration/` directory provides the UT Drupal Kit itself, along with Drupal core and other functionality.

**Click the visualization for more detail.**

[![Visualization of Composer dependencies](https://drupalkit-test.its.utexas.edu/docs/_images/composer-dependencies.png)](https://drupalkit-test.its.utexas.edu/docs/dependencies/)
