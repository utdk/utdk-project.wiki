- [Add-ons](#add-ons)
- [Composer-based scaffolding](#composer-based-scaffolding)
- [Exact version constraint](#exact-version-constraint)
- [Kernel of the UT Drupal Kit](#kernel-of-the-ut-drupal-kit)
- [Next significant release operator](#next-significant-release-operator)
- [Root package](#root-package)
- [Upstream-based scaffolding](#upstream-based-scaffolding)


## Add-ons
UT Drupal Kit add-ons are extra features designed for specific use cases, such as profile pages for faculty or staff, news, and events. They are not included with the base distribution, but are separate packages that must be added to a site’s codebase by a developer.

See https://drupalkit.its.utexas.edu/docs/addons/index.html

## Composer-based scaffolding
Files are provided by a scaffolding-enabled package (**Package doing scaffolding**) to another package (**Package being scaffolded**) which holds the scaffolding package as a dependency (or is itself the scaffolding package).
- Source: Package doing scaffolding
- Destination: Package being scaffolded (Site specific repository)
- Update: Files are automatically re-scaffolded any time that the Composer update or install events are fired (see [plugin code](https://github.com/drupal/core-composer-scaffold/blob/4825cb5234c28dff79ad298db582dfb23ff4ca59/Plugin.php#L54-L61)). Note that the Composer events in question should be fired by the PBS update procedure listed below.
- VCS: Generally avoided

This method is:
1. Commonly provided by the [core-composer-scaffold](https://github.com/drupal/core-composer-scaffold) Composer plugin
1. General guidelines as provided by the plugin (see [Managing Scaffold Files](https://github.com/drupal/core-composer-scaffold#managing-scaffold-files))
    - >Scaffold files should be treated the same way that the `vendor` directory is handled.
1. Functional highlights ([core-composer-scaffold](https://github.com/drupal/core-composer-scaffold))
    - **Package being scaffolded**: 
        - Prevent files from being overwritten by the "package doing scaffolding" (see [Excluding Scaffolding Files](https://github.com/drupal/core-composer-scaffold#excluding-scaffold-files))
        - By default, files that are successfully scaffolded will be automatically added to an appropriate `.gitignore` file relative to their location. (see [gitignore](https://github.com/drupal/core-composer-scaffold#gitignore))
    - **Package doing scaffolding**:
        - Files can be determined to be scaffolded once, not added to a `.gitignore` file and not overwritten by subsequent updates (see [Overwrite](https://github.com/drupal/core-composer-scaffold#overwrite))
    - **Package being scaffolded**/**Package doing scaffolding**:
        - The permission to write scaffolding files can be delegated to individual dependencies, which can also delegate scaffolding permission to individual dependencies, ad nauseum (see [Defining Project Locations](https://github.com/drupal/core-composer-scaffold#defining-project-locations))

## Exact version constraint
This refers to syntax which tells Composer to install 'this version and version only'. See https://getcomposer.org/doc/articles/versions.md#exact-version-constraint

In contrast, developers may use a [next significant release operator](#next-significant-release-operator) to specify a range of applicable updates.

## Kernel of the UT Drupal Kit
The "kernel" (or  "distribution kernel") refers to the components that provides the base installation of the UT Drupal Kit and which provides functionality intrinsic to it. This consists of a Drupal installation profile, as well as a collection of custom modules, a number of contributed module dependencies, and scaffolding files. 

The kernel itself is bundled as a single Composer package, [`utdk_profile`](https://github.com/utdk/utdk_profile).

In contrast, the starting theme, Forty Acres, and the [add-ons](#add-ons) are not part of the kernel.

## Next significant release operator
This refers to Composer syntax used to specify a range of applicable updates that can be applied. See https://getcomposer.org/doc/articles/versions.md#next-significant-release-operators

Using a next significant release operator strategy bypasses setting an [exact version constraint](#exact-version-constraint), which will tell Composer to install 'this version and version only'.

## Root package
The main `composer.json` that defines your project requirements. See https://getcomposer.org/doc/04-schema.md#root-package

## Upstream-based scaffolding
Files are provided in an "upstream repository" already in place in the manner of a starter template.

- Source: Pantheon upstream repository
- Destination: Site specific repository
- Update: Files are updated any time that the **Pantheon upstream repository** is updated and a code update is initialized by a Pantheon user with sufficient permissions. This may be accomplished via the Pantheon Dashboard GUI or through terminus CLI commands.
- VCS: Generally assured by Pantheon upstream update scripts?