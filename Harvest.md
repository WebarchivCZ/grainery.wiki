## harvestName
Název sklizně definovaný WARCy. WARCy definující stejnou sklizeň se řadí jako její součásti.

_př. Serials 2013-07-1M_ArchiveIt_

## date
Datum zahájení sklizně (ve formátu rok/měsíc/den  hodiny/minuty/vteřiny [%Y-%m-%dT%H:%M:%SZ"]).

_př. 2014-05-15T15:52:20Z_

## harvestID 
Jedinečné označení (identifikátor) sklizně (URN = Uniform Resource Name) sloužící k jednoznačné identifikaci sklizně, jeho pomocí lze na obsah odkazovat, typ identifikátoru podle normy UUID. Je počítán jako UUID5 dle NAMESPACE_DNS a názvu sklizně pomocí algoritmu SHA1. Je tedy zpětně rozklíčovatelný, což zvyšuje jeho sémantickou hodnotu.

_př. urn:uuid:621f785e-9401-4be2-bb48-1039960748fc_

## harvestType 
Označuje, o jaký typ sklizně se jedná, například o měsíční sklizeň, celoplošnou sklizeň, jednorázovou sklizeň apod.
může nabývat kombinace hodnot:
V - výběrová sklizeň 
T - tematická sklizeň 
1M - měsíční frekvence 
2M - dvouměsíční frekvence 
6M - 6ti měsíční frekvence 
12M - roční frekvence 
V-1 - jednorázová sklizeň 
CZ18 - celoplošná sklizeň
ArchiveIt - jednorázová sklizeň nových semínek

_př. 1M_ArchiveIt_

## size
Velikost sklizně v bytech, součet velikostí všech komprimovaných kontejnerů.

_př. 239821_
