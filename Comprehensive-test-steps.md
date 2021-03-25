This document includes steps for testing based on scenarios identified in https://docs.google.com/spreadsheets/d/1Bz3I8ruuuq2uaMciUClSJyVJ2wQfX3KuDBmCDUys7Vg/edit#gid=0


## A developer can locally scaffold and install a fully functional codebase*
* Prerequisite: Docksal is installed

```
composer create-project utexas/utdk-project mysite --stability=dev --remove-vcs
composer require utexas/utdk_localdev
fin init && fin init-site --wcs
```

Without specified local tooling:

1. Run `composer create-project utexas/utdk-project mysite --stability=dev --remove-vcs`
1. Use the local web environment tooling of your choice to provide a web host and database connection
1. Go to http://mysite.docksal and install via the UI
