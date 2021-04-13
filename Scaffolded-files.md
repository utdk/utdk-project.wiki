# utdk-project files

| file                                          | update strategy          | source project                         | target location                                                        | overridden by         | `"overwrite": false`
| --------------------------------------------- | ------------------------ | -------------------------------------- | ---------------------------------------------------------------------- | ----------------------| --------------------|
| `.editorconfig`                               | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/.editorconfig`
| `.gitattributes`                              | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/.gitattributes`
| `.gitignore`                                  | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/.gitignore`
| `COPYRIGHT.txt`                               | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/COPYRIGHT.txt`
| `LICENSE`                                     | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/LICENSE`                 
| `README.md`                                   | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/README.md`
| `composer.json`                               | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/composer.json`
| `pantheon.upstream.yml`                       | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/pantheon.upstream.yml`
| `settings.php`                                | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[web-root]/sites/default/.settings.php`
| `upstream-configuration/`                     | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/upstream-configuration/`
| `.htaccess`                                   | `utdk-project`/ upstream | `utexas/utdk-project` (self)           | `[project-root]/config/.htaccess`
| | | |
| `.editorconfig`                               | `core-composer-project`  | `drupal/core`                          | `[project-root]/.editorconfig`                                         | `utexas/utdk-project`  |
| `.gitattributes`                              | `core-composer-project`  | `drupal/core`                          | `[project-root]/.gitattributes`                                        | `utexas/utdk-project`  |
| `.csslintrc`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/.csslintrc`
| `.eslintignore`                               | `core-composer-project`  | `drupal/core`                          | `[web-root]/.eslintignore` 
| `.eslintrc.json`                              | `core-composer-project`  | `drupal/core`                          | `[web-root]/.eslintrc.json` 
| `.ht.router.php`                              | `core-composer-project`  | `drupal/core`                          | `[web-root]/.ht.router.php` 
| `.htaccess`                                   | `core-composer-project`  | `drupal/core`                          | `[web-root]/.htaccess` 
| `example.gitignore`                           | `core-composer-project`  | `drupal/core`                          | `[web-root]/example.gitignore`
| `.index.php`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/index.php`
| `INSTALL.txt`                                 | `core-composer-project`  | `drupal/core`                          | `[web-root]/INSTALL.txt`
| `README.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/README.txt`
| `robots.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/robots.txt`
| `update.php`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/update.php`
| `web.config`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/web.config`
| `README.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/README.txt`
| `development.services.yml`                    | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/development.services.yml`
| `example.settings.local.php`                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/example.settings.local.php`
| `example.sites.php`                           | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/example.sites.php`
| `default.services.yml`                        | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/default/default.services.yml`
| `default.settings.php`                        | `core-composer-project`  | `drupal/core`                          | `[web-root]/sites/default/default.settings.php`
| `README.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/modules/README.txt`
| `README.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/profiles/README.txt`
| `README.txt`                                  | `core-composer-project`  | `drupal/core`                          | `[web-root]/themes/README.txt`
| | | |
| `.drush-lock-update`                          | `core-composer-project`  | `pantheon-systems/drupal-integrations` | `[project-root]/.drush-lock-update`                                    
| `default.services.pantheon. preproduction.yml` | `core-composer-project`  | `pantheon-systems/drupal-integrations` | `[web-root]/sites/default/default.services.pantheon. preproduction.yml` |
| `settings.pantheon.php`                       | `core-composer-project`  | `pantheon-systems/drupal-integrations` | `[web-root]/sites/default/settings.pantheon.php`
| `settings.php`                                | `core-composer-project`  | `pantheon-systems/drupal-integrations` | `[web-root]/sites/default/settings.php`                                |`utexas/utdk-project`
| | | |
| `settings.php`                                | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/sites/default/settings.php`                                |`utexas/utdk-project`  | yes                |
| `android-chrome-192x192.png`                  | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/android-chrome-192x192.png`
| `android-chrome-512x512.png`                  | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/android-chrome-512x512.png`
| `apple-touch-icon.png`                        | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/apple-touch-icon.png`
| `browserconfig.xml`                           | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/browserconfig.xml`
| `.gitignore`                                  | `core-composer-project`  | `utexas/utdk_profile`                  | `[project-root]/.gitignore`                                            |`utexas/utdk-project`  | yes                |
| `favicon.ico`                                 | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/favicon.ico`
| `mstile-150x150.png`                          | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/mstile-150x150.png`
| `safari-pinned-tab.svg`                       | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/safari-pinned-tab.svg`
| `site.webmanifest`                            | `core-composer-project`  | `utexas/utdk_profile`                  | `[web-root]/site.webmanifest`

