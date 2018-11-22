# Konfigurační soubor
Základní obecná nastavení se nachází v souboru frontend/config/config.py

    DEBUG = False

    nastavení počtu řádků u všech tabulek 
    ROW_LIMIT = 50

    základní nastavení Mongo databáze
    DBNAME = 
    HOST = 
    PORT = 
    
    názvy MONGODB kolekcí, Grainery potřebuje celkem tři kolekce
    HARVEST = mongo.db.harvest
    CONTAINER = mongo.db.container
    INDEX = mongo.db.cdx


Nastavení pro produkční prostředí
Rozšířené nastavení připojení k Mongo databázi


    class ProductionConfig(Config):
    # mongodb user credentials for production run
    USERNAME = ''
    PASSWORD = ''
    MONGO_URI = ('mongodb://'
                 + USERNAME
                 + ':'
                 + PASSWORD
                 + '@'
                 + Config.HOST
                 + ':'
                 + Config.PORT
                 + '/'
                 + Config.DBNAME)



Pro vývojářské prostředí se pak využívá konektor bez přihlašovacích údajů a je zapnutý debug mód
 

    class DevelopmentConfig(Config):
    DEBUG = True
    MONGO_URI = ('mongodb://'
                 + Config.HOST
                 + ':'
                 + Config.PORT
                 + '/'
                 + Config.DBNAME)