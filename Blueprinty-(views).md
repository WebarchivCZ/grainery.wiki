Aplikace využívá systému Flask blueprintů. Každá logická část aplikace má vlastní blueprint, tak aby byl kód víáce přehledný.

## dashboard.py
Zde se nachází kód pro dashboardy a jsou zde inicializovány všechny grafy. 

routes:
* /
* /dashboard-containers

## harvests.py
Zobrazení dat, stránky s jednotlivých tabulkami a navigace v nich.

Každý metadatový záznam má svoji výčtovou tabulku a tabulku s výpisem. Výpis sklizní a indexů je dostupný z dashboardu, výpis kontejnerů pak ze sklizně, ke které náleží. 

V souboru jsou definovány dotazy do databáze a cesty k HTML templates, které se starají o zobrazení samotní stránky a prezentaci metadat.

routes:
* /harvests
* /harvest
* /container
* /containers
* /cdxs
* /cdx

## search.py
Fulltextové vyhledávání, prozatím se vyhledává pouze v tabulce harvest a pomocí harvestID

routes:
* /search
