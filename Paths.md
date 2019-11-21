## basic
Jde o pole pro recType: container, cdx. Obsahuje podpole:

### absolute

Absolutní cesta k fyzickému uložení na systému. Prozatimní údaj.

`'absolute': '/mnt/archive/13/serials/Serials-2013-07-1M_ArchiveIt'`

### parentDir

Materská zložka obsahující dany soubor. Dle názvový konvence je často jmenovaná názvem sklizně. Pro určení názvu je to údaj ale víceméně jenom indikativní, díky různým operacím na úložišti a lidskému faktoru při nastavování sklizně.

`'parentDir': 'Serials-2013-07-1M_ArchiveIt'`

## Další závislá pole

Pole su závislá na druhu recType:

### harvestID
UUID sklizně. Užíva sa u recType: container, cdx, zdroj harvest - harvestID.

### warcID
UUID warcu. Užíva sa u recType: cdx, zdroj container - warcID.

### cdxID
UUID warcu. Užíva sa u recType: container, zdroj cdx - cdxID

### warcsFilenames
list nekracených Filenames jednotlivých warců patřících recType: harvest

### warcsID
list jednotlivých warců patřících recType: harvest. Zdroj container - warcID.

### cdxsID
list jednotlivých warců patřících recType: harvest. Zdroj cdx - cdxID.