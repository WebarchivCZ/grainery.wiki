# Konfigurační soubor
Základní obecná nastavení

    `DEBUG = False`

    nastavení počtu řádků u všech tabulek 
    `ROW_LIMIT = 50`

    základní nastavení Mongo databáze
    `DBNAME = `
    `HOST = `
    `PORT = `

Nastavení pro produkční prostředí
    Rozšířené nastavení připojení k Mongo databázi

``class ProductionConfig(Config):``
    ``# mongodb user credentials for production run``
    ``USERNAME = ''``
    ``PASSWORD = ''``
    ``MONGO_URI = ('mongodb://'``
                 ``+ USERNAME``
                 ``+ ':'``
                 ``+ PASSWORD``
                 ``+ '@'``
                 ``+ Config.HOST``
                 ``+ ':'``
                 ``+ Config.PORT``
                 ``+ '/'``
                 ``+ Config.DBNAME)``


Pro vývojářské prostředí se pak využívá konektor bez přihlašovacích údajů a je zapnutý debug mód

`class DevelopmentConfig(Config):`
    `DEBUG = True`
    `MONGO_URI = ('mongodb://'`
                 `+ Config.HOST`
                 `+ ':'`
                 `+ Config.PORT`
                 `+ '/'`
                 `+ Config.DBNAME)`