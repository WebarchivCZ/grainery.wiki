Soubor s pomocnými funkcemi, které jsou sdílené napříč aplikací.

`def paginationQuery(collection, page, cond={}, limit=Config.ROW_LIMIT):`
    `"""Vrátí stanovený počet řádků (limit) a přeskočí jich o offset`



`def lastImport(collection):`
    `"""Vrátí poslední vytvořený záznam v kolekci"""`
   


`def dataframeFromColumn(cursor, column):`
    `""" Vytvoří vlastní dataframe ze sloupce, který obsahuje pouze`
        `dictionary  """`
