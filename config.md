# Konfigurační soubor
Základní obecná nastavení se nachází v souboru frontend/config/config.py
Nachází se zde nastavení pro připojení do databáze a nastavení parametrů aplikace.

    # mongo connection settings
    DBNAME = ''
    PORT = ''
    HOST = ''

    # mongodb user credentials
    USERNAME = ''
    PASSWORD = ''

    # app parameters settings
    # debug mode, for production run should be false
    DEBUG = False

    # number of rows in tables
    ROW_LIMIT = 50

Také zde dochází k finálnímu vytvoření mongo URI

    # creating mongo URI
    if USERNAME != '' and PASSWORD != '':
        MONGO_URI = ('mongodb://'
                     + USERNAME
                     + ':'
                     + PASSWORD
                     + '@'
                     + HOST
                     + ':'
                     + PORT
                     + '/'
                     + DBNAME)
    else:
        MONGO_URI = ('mongodb://'
                     + HOST
                     + ':'
                     + PORT
                     + '/'
                     + DBNAME)



