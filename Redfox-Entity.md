# RedFox Entity

Semmi sem lehet szemléletesebb egy példakódnál, melyben létrehozunk egy új felhasználót, feltöltjük adatokkal, majd elmentjük adatbázisba.

```php
$user = new User();
$user->name = 'Elvis Presley';
$user->password = 'vegas';
$user->email = 'elvis@presley.com';
$newUserId = $user->save();
```
Az entitás osztályok teljesen üresen jönnek létre, minden további metódust, amit használnak neked kell megírnod, hiszen azok már az entitásaid sajátjai lesznek.

De ez nem azt jelenti, hogy az entitások buták, sőt az entitás nyújt kaput a repositoryk irányába is.

## Statikus metódusai
Bizony vannak statikus metódusai, mert egy két példányosítást rá kell bízzunk. Annyira rábízzuk, hogy például a repository és model osztályokból példányokat kézzel te nem is fogsz példányosítani, azokat mind az entitás osztály statikus metódusaira bízhatod.

#### Entity::repository():Repository
Ez az a medótus, aki a repository singletont odaadja számodra.

#### Entity::model():Model
Ez pedig egy a hozzá tartozó model osztály egy példányát adja vissza.

## Konstruktor
#### __construct($data = null, Repository $repository = null)

* $data

> Amennyiben null az értéke, akkor egy üres objektum jön léter. Amennyiben viszont egy tömb, akkor az új objektum mezőit feltölti a tömbben kapott értékekkel.

* $repository

> Az esetek többségében nem kell megadni, csak akkor ha ugyan azt az entitást több repository-n keresztül is elérheted. Ez ritka mint a fehér holló. Vagy annál is ritkább.

## Metódusai
#### isExists():bool
Megmondja, hogy az adott entitás el lett e már mentve adatbázisba. Lényegében azt vizsgálja, hogy az id mezőjének értéke null érték e.

#### isDeleted():bool
Amikor törölsz egy entitás objektumot pl.: (`$user->delete()`), akkor az objektumod nem veszik el, de beállítja magának, hogy ő már egy törölt elem. Ezt azért nagyon fontos nyilvántartani, mert ha egy törölt elemet újból elmentenél a save() metódus hívásával, akkor a mentés előtt törölni fogja az objektumod id-ját.

#### save()
Elmenti az objektumodat és visszatérési értékként annak id-ját adja vissza, függetlenül attól, hogy a save() az adott pillanatban insertet vagy update-et hajtott e végre.

#### delete()
Törli az entitáshoz tartozó adatbázis sort.

#### getRawData()
Visszaadja az entitáshoz tartozó [Record](redfox-record) nyers adatait.

#### setRepository(Repository $repository = null, $keepId = false)

## Magic methods
#### __get()
#### __set()
#### __toString()


## Esemény figyelők
onBeforeInsert():bool
onBeforeUpdate():bool
onBeforeDelete():bool
onInsert()
onUpdate()
onDelete()
