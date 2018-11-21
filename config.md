# basic security settings
    DEBUG = False

    # app settings
    ROW_LIMIT = 50

    # mongodb connection settings
    DBNAME = 'grainery'
    HOST = 'localhost'
    PORT = '27017'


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
                 + Config.DBNAME