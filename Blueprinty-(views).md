Aplikace využívá systému Flask blueprintů. Každá logická část aplikace má vlastní blueprint, tak aby byl kód víáce přehledný.

## dashboard.py
Zde se nachází kód pro dashboardy a jsou zde inicializovány všechny grafy. 

routes:
* /
* /dashboard-containers

## harvests.py
Zobrazení dat, stránky s jednotlivých tabulkami a navigace v nich.

routes:
* /harvests
* /harvest
* /container
* /containers

## search.py
Fulltextové vyhledávání, prozatím se vyhledává pouze v tabulce harvest a pomocí harvestID
TODO rozšířit vyhledávání pro další pole

routes:
* /search
