This document includes steps for testing based on scenarios identified in https://docs.google.com/spreadsheets/d/1Bz3I8ruuuq2uaMciUClSJyVJ2wQfX3KuDBmCDUys7Vg/edit#gid=0


## A developer can locally scaffold and install a fully functional codebase

```
composer create-project utexas/utdk-project mysite --stability=dev --remove-vcs
composer require utexas/utdk_localdev
mkdir -p .docksal && mv vendor/utexas/utdk_localdev/* .docksal/
fin init && fin init-site --wcs
```