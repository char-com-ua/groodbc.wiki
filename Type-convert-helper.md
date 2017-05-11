In each script there is a helper available with name `$`

## methods available
* `$.toDate( string )`

   tries converts string to date with most usable formats:
   `yyyy-MM-dd'T'HH:mm:ss`, `yyyy-MM-dd HH:mm:ss`, `yyyy-MM-dd`

* `$.toDecimal( object )`

   converts object (string or number) to a decimal (java.math.BigDecimal)

## example
```groovy
select = {Decimal PET_ID->
    ROOT.document.pets.pet.find{ $.toDecimal(it.id)==PET_ID }.collect{ [
        PET_NAME   : it.name,
        PET_BIRTH  : $.toDate(it.birth),
    ] }
}
```
