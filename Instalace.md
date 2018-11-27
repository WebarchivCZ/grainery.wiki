# Jak nainstalovat Grainery

## Frontend
1. Grainery je aplikace postavená na frameworku Flask, který je napsaný v Pythonu a je testovaný na Pythonu 3.7.0
3. Grainery ke svému chodu vyžaduje MongoDB, nejprve vytvořte databázi **grainery** a v ní tři kolekce: **harvest, container, cdx**
4. Dalším krokem je vytvoření indexu pro full textové vyhledávání v kolekci harvest. Vytvoření indexu v Mongo shellu
```
set db grainery

db.harvest.createIndex( { "harvest.name": "text", "harvest.harvestID": "text" } )
```


5. Připojení aplikace k MongoDB se nastavuje v [[config]] souboru frontend/config/config.py (při první instalaci přepište `config_default.py` na `config.py`)


6. Dále potřebuje k chodu Python balíčky uvedené v souboru requirements.txt, instalace na MacOs pomocí PIPu
 
`pip3 install -r requirements.txt`


Grainery má defaultně nastavenou produkční konfiguraci, v případě potřeby je to možné změnit v souboru app.py, kde se přepíše řádek `Configuration = cfg.ProductionConfig` na `Configuration = cfg.DevelopmentConfig`