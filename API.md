Grainery umožňuje stahovat data o sklizních a kontejner pomocí REST API ve formátu JSON.

Možné požadavky:

* `api/harvests`

    * vypíše seznam všech sklizní ve zkrácené formě (název, datum a harvestID)

* `api/harvest/<id>`

    * vypíše informace o jedné konkrétní sklizni. Jako id se použije harvestID, které je možné získat z předchozího požadavku

* `api/containers/<harvestID>`

    * vypíše seznam názvů všech kontejnerů konkrétní sklizně. HarvestID je stejné jako u předchozího požadavku.

* `api/container/<filename>`

    * vypíše kompletní informace o konkrétním kontejneru. Filename je možné získat z předchozího požadavku.
