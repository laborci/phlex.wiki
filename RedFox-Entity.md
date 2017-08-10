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

## Docblock

Ha lefuttattad a dekorátor scriptet, akkor az entitás osztályod tetején láhatsz egy docblock részt. Ez azért jön létre (azokról a sorokról beszélünk, amik px: -el kezdődnek), hogy az IDE, amiben dolgozol jobban tudja szolgálni a kényelmedet. Ilyen px: ... dokumentációs sorokkal találkozhatsz a modelben és a repositoryban is, de ha nem akarsz magaddal kiszúrni, akkor nem piszkálod, nem törlöd őket! :)

## Statikus metódusai
Bizony vannak statikus metódusai, mert egy két példányosítást rá kell bízzunk. Annyira rábízzuk, hogy például a **repository** és **model** osztályokból objektumokat kézzel te nem is fogsz példányosítani, azokat mind az entitás osztály statikus metódusaira bízhatod.

---

##### `Entity::repository():Repository`
Ez az a medótus, aki a repository singletont odaadja számodra.

---

##### `Entity::model():Model`
Ez pedig egy a hozzá tartozó model osztály egy példányát adja vissza.

## Konstruktor

##### `__construct($data = null, Repository $repository = null)`

Amennyiben null a **$data** értéke, akkor egy üres objektum jön léter. Amennyiben viszont egy tömb, akkor az új objektum mezőit feltölti a tömbben kapott értékekkel.

Az esetek többségében a **$repository**-t nem kell megadnod - az alapértelmezett repository-t használja -, csak akkor ha ugyan azt az entitást több repository példányon keresztül is elérheted.

## Metódusai
##### `isExists():bool`
Megmondja, hogy az adott entitás el lett e már mentve adatbázisba. Lényegében azt vizsgálja, hogy az id mezőjének értéke null érték e.

---

##### `isDeleted():bool`
Amikor törölsz egy entitás objektumot pl.: (`$user->delete()`), akkor az objektumod nem veszik el, de beállítja magának, hogy ő már egy törölt elem. Ezt azért nagyon fontos nyilvántartani, mert ha egy törölt elemet újból elmentenél a save() metódus hívásával, akkor a mentés előtt törölni fogja az objektumod id-ját.

---

##### `save():int`
Elmenti az objektumodat és visszatérési értékként annak id-ját adja vissza, függetlenül attól, hogy a save() az adott pillanatban insertet vagy update-et hajtott e végre.

---

##### `delete()`
Törli az entitáshoz tartozó adatbázis sort.

---

##### `getRawData():array`
Visszaadja az entitáshoz tartozó Recordban tárolt nyers adatokat.

---

##### `setRepository(Repository $repository = null, $keepId = false)`

## Auto getterek és setterek
Nem vagyunk hívei a getter és setter metódusok hívásának, főleg akkor nem, amikor teljesen egyértelműen tulajdonságok kiolvasásáról/beállításáról van szó. Hiszen a php-ben ezért lehet beállítani láthatóságot a tulajdonságoknak. Viszont nyilván van az az eset, amikor egy-egy tulajdonságot, vagy valami annak látszót, egy metódus mögé kell rejteni. Ez esetben viszont zavaró az, hogy bizonyos tulajdonságokat ténylegesen tulajdonságként érhet el az ember, bizonyosakat meg különböző metódusok hívásán keresztül.

A php beépített `__get($name)` és `__set($name, $value)` metódusát építeni bővíteni viszont épp csak egy kicsit jobb dolog, mint a pokolban jégszobrot faragni.

Az entitás, amennyiben olyan tulajdonságot kérdezel tőle, amit nem láthatsz (vagy mert tényleg nem láthatod, vagy mert nem is létezik) meg fogja nézni, hogy írtál e hozzá a következő formában getter/setter függvényeket:

```php
echo $user->fullName;
$user->fullName = "Johnny Cash";

class User extends Entity{

	protected $firstName;
	protected $lastName;

	function __getFullName(){
		return $this->firstName.' '.$this->lastName;
	}

	function _setFullName($value){
		$name = explode(' ', $value, 2);
		$this->firstName = $name[0];
		$this->lastName = $name[1]
	}	
}
```

## ToString

##### `__toString()`
A __toString metódus az entitásban alapból létezik, az $id mező értékét adja vissza. Te bármikor felülírhatod! Sőt, ha bármilyen kicsi értelme van, már írd felül!

```php
echo $user;
// prints: "Johnny Cash"

class User extends Entity{
	function __toString(){
		return $this->firstName.' '.$this->lastName;
	}
}
```

## Esemény figyelők

### Esemény előtt

A következő metódusok mind az események előtt futnak le. Amennyiben a visszatérési értékük false, leállítják a folyamatot.

##### `onBeforeInsert():bool`
##### `onBeforeUpdate():bool`
##### `onBeforeDelete():bool`


### Esemény után

A következő metódusok az események megtörténte után futnak le automatikusan.

##### `onInsert()`
##### `onUpdate()`
##### `onDelete()`

## Record

Az entitás nem tárolja a saját adatait,  csak egy rekord objektumot. A rekord objektum az, aki tárolja a nyers adatbázisból érkező adatokat és szükség esetén fordítja őket. (pl.: MySql DateTime stringből php DateTime objektumot készít, és viszont) Az adatok kezelését a modellben megadott módon teszi.