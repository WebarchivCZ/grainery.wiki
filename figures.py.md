Soubor s definicí jednotlivých grafů. 

Pokud není uvedeno jinak grafy pracují s _pandas.Series_ a využívají knihovnu Bokeh, konkrétně _bokeh.embed; bokeh.plotting_

**def harvestPerYear(x, y)**

vytvoření širšího lineárního plot grafu pro počet sklizní za rok, vyžaduje roky a počet sklizní pro jednotlivé roky
 
**sizePerYear(x, y)**

vytvoření lineárního plot grafu pro velikost sklizní za rok, vyžaduje roky a velikost sklizní pro jednotlivé roky

**sizeGrowth(x, y)**

vytvoření grafu s nárůstem velikost, vyžaduje roky a k nim narůstající velikost

**typesPie(types)**

koláčový graf s jednotlivými soubory, vyžaduje _dictionary_ s jednotlivými typy s jejich počtem výskytů
jsou využity _bokeh.palettes_ a _bokeh.transform_ pro dynamické vygenerování legendy a barevného schématu
 