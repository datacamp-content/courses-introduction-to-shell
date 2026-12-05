---
title: Új eszközök létrehozása
description: >-
  Az előzmények (history) segítségével néhány billentyűleütéssel megismételhetsz
  dolgokat, a pipe-okkal pedig meglévő parancsokat kombinálhatsz új parancsok
  létrehozásához. Ebben a fejezetben megnézzük, hogyan léphetsz egy lépéssel
  tovább, és hozhatsz létre saját, új parancsokat.
lessons:
  - nb_of_exercises: 9
    title: Hogyan szerkeszthetek egy fájlt?
---

## Hogyan szerkeszthetek egy fájlt?

```yaml
type: ConsoleExercise
key: 39eee3cfc0
xp: 100
```

A Unixban zavarba ejtően sokféle szövegszerkesztő létezik.
Ezen a tanfolyamon
egy egyszerű szerkesztőt, a Nanót fogjuk használni.
Ha beírod, hogy `nano filename`,
megnyitja a `filename` fájlt szerkesztésre
(vagy létrehozza, ha még nem létezik).
A nyílbillentyűkkel mozoghatsz,
a backspace-szel törölhetsz karaktereket,
egyéb műveleteket pedig billentyűkombinációkkal végezhetsz:

- `Ctrl` + `K`: sor törlése.
- `Ctrl` + `U`: sor törlésének visszavonása.
- `Ctrl` + `O`: fájl mentése (az „O" az angol „output" szóra utal). _A fájlnév megerősítéséhez az Enter billentyűt is le kell nyomnod!_
- `Ctrl` + `X`: kilépés a szerkesztőből.

`@instructions`
Futtasd a `nano names.txt` parancsot, hogy megnyiss egy új fájlt szerkesztésre a saját mappádban,
és írd bele a következő négy sort:

```
Lovelace
Hopper
Johnson
Wilson
```

A leírtak mentéséhez
nyomd meg a `Ctrl` + `O` kombinációt a fájl kiírásához,
majd az Enter billentyűt a fájlnév megerősítéséhez,
végül a `Ctrl` + `X` kombinációt a szerkesztőből való kilépéshez.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/names.txt /home/repl
```

`@sct`
```{python}
patt = "Belefoglalta a(z) `%s` sort a `names.txt` fájlba? Használja újra a `nano names.txt` parancsot a fájl frissítéséhez. A mentéshez használja a `Ctrl` + `O`, a kilépéshez pedig a `Ctrl` + `X` billentyűkombinációt."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/names.txt').multi(
        has_code(r'Lovelace', incorrect_msg=patt%'Lovelace'),
        has_code(r'Hopper', incorrect_msg=patt%'Hopper'),
        has_code(r'Johnson', incorrect_msg=patt%'Johnson'),
        has_code(r'Wilson', incorrect_msg=patt%'Wilson')
    )
)
Ex().success_msg("Szép munka! Irány a következő!")
```

---

## Hogyan rögzíthetem, hogy mit csináltam az imént?

```yaml
type: BulletConsoleExercise
key: 80c3532985
xp: 100
```

Amikor egy bonyolultabb elemzést végzel,
gyakran szeretnéd feljegyezni, hogy milyen parancsokat használtál.
Ezt a már megismert eszközökkel teheted meg:

1. Futtasd le a `history` parancsot.
2. Vezesd át az eredményét a `tail -n 10` parancsnak (vagy annyi utolsó lépésnek, amennyit meg szeretnél őrizni).
3. Irányítsd ezt át egy fájlba, amelynek neve legyen például `figure-5.history`.

Ez jobb megoldás, mint papírra vagy egy laborfüzetbe jegyzetelni,
mert garantáltan egyetlen lépés sem marad ki.
Ugyanakkor remekül szemlélteti a parancssor egyik alapgondolatát is:
egyszerű eszközök, amelyek szövegsorokat állítanak elő és dolgoznak fel,
nagyon sokféleképpen kombinálhatók,
hogy sokféle problémát megoldj velük.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 144ca955ca
xp: 35
```

`@instructions`
Másold a `seasonal/spring.csv` és a `seasonal/summer.csv` fájlokat a saját mappádba.

`@hint`
Használd a `cp` parancsot a másoláshoz, a `~` jelet pedig a saját mappád elérési útjának rövidítéseként.

`@solution`
```{shell}
cp seasonal/s* ~

```

`@sct`
```{python}
msg="Használta a `cp seasonal/s* ~` parancsot a szükséges fájlok másolásához a saját könyvtárába?"
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/spring.csv', missing_msg=msg).\
        has_code(r'2017-01-25,wisdom', incorrect_msg=msg),
    check_file('/home/repl/summer.csv', missing_msg=msg).\
        has_code(r'2017-01-11,canine', incorrect_msg=msg)
)
Ex().success_msg("Figyelemre méltó nyilvántartás! Ha elgépelt valamelyik parancsot, mindig használhatja a `nano` parancsot, hogy utólag megtisztítsa az elmentett előzményfájlt.")
```

***

```yaml
type: ConsoleExercise
key: 09a432e4df
xp: 35
```

`@instructions`
Használd a `grep` parancsot a `-h` kapcsolóval (hogy ne írja ki a fájlneveket),
és a `-v Tooth` kapcsolóval (hogy kiválaszd azokat a sorokat, amelyek *nem* egyeznek a fejléccel)
az adatrekordok kiválasztásához a `spring.csv` és a `summer.csv` fájlokból, ebben a sorrendben,
és irányítsd az eredményt a `temp.csv` fájlba.

`@hint`
A kapcsolókat a fájlnevek elé írd.

`@solution`
```{shell}
grep -h -v Tooth spring.csv summer.csv > temp.csv

```

`@sct`
```{python}
msg1 = "Győződjön meg róla, hogy a `grep` parancs kimenetét a `>` segítségével a `temp.csv` fájlba irányítja!"
msg2 = "Használta a `grep -h -v ___ ___ ___` parancsot (töltse ki az üres helyeket) a `temp.csv` feltöltéséhez?"
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/temp.csv', missing_msg=msg1).multi(
        has_code(r'2017-08-04,canine', incorrect_msg=msg2),
        has_code(r'2017-03-14,incisor', incorrect_msg=msg2),
        has_code(r'2017-03-12,wisdom', incorrect_msg=msg2)
    )
)
```

***

```yaml
type: ConsoleExercise
key: c40348c1e5
xp: 30
```

`@instructions`
Vezesd át a `history` parancs kimenetét a `tail -n 3` parancsnak,
és irányítsd az eredményt a `steps.txt` fájlba,
hogy elmentsd az utolsó három parancsot egy fájlba.
(Három parancsot kell elmentened, nem csak kettőt,
mert maga a `history` parancs is bekerül a listába.)

`@hint`
Ne feledd, az átirányítás `>` jellel mindig az egymásba vezetett parancsok sorozatának a végén áll.

`@solution`
```{shell}
history | tail -n 3 > steps.txt

```

`@sct`
```{python}
msg1="Győződjön meg róla, hogy a parancs kimenetét a `steps.txt` fájlba irányítja át."
msg2="Használta a `history | tail ___ ___` parancsot (töltse ki a hiányzó részeket) a `steps.txt` feltöltéséhez?"
Ex().multi(
    has_cwd('/home/repl'),
    # When run by the validator, solution3 doesn't pass, so including a has_code for that
    check_or(
        check_file('/home/repl/steps.txt', missing_msg=msg1).multi(
            has_code(r'\s+1\s+', incorrect_msg=msg2),
            has_code(r'\s+3\s+history', incorrect_msg=msg2)
        ),
        has_code(r'history\s+|\s+tail\s+-n\s+4\s+>\s+steps\.txt')
    )
)
Ex().success_msg("Szép munka! Lépjünk egy szinttel feljebb!")
```

---

## Hogyan menthetem el a parancsokat, hogy később újra lefuttathassam őket?

```yaml
type: BulletConsoleExercise
key: 4507a0dbd8
xp: 100
```

Eddig interaktívan használtad a shellt.
Mivel azonban a begépelt parancsok egyszerű szövegek,
elmentheted őket fájlokba, hogy a shell újra és újra lefuttathassa azokat.
Ahhoz, hogy felfedezd ezt a hasznos lehetőséget,
írd be a következő parancsot egy `headers.sh` nevű fájlba:

```{shell}
head -n 1 seasonal/*.csv
```

Ez a parancs kiválasztja az első sort a `seasonal` könyvtár összes CSV-fájljából.
Miután létrehoztad a fájlt,
a következő beírásával futtathatod:

```{shell}
bash headers.sh
```

Ezzel megmondod a shellnek (amely valójában egy `bash` nevű program),
hogy futtassa a `headers.sh` fájlban található parancsokat,
ami ugyanazt az eredményt adja, mintha közvetlenül futtatnád a parancsokat.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 316ad2fec6
xp: 50
```

`@instructions`
A `nano dates.sh` paranccsal hozz létre egy `dates.sh` nevű fájlt,
amely a következő parancsot tartalmazza:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

Ezzel kinyerheted az első oszlopot a `seasonal` könyvtár összes CSV-fájljából.

`@hint`
Illeszd be a megadott parancsot a fájlba extra üres sorok vagy szóközök nélkül.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/dates.sh ~

```

`@sct`
```{python}
msg = "Belefoglalta a `cut -d , -f 1 seasonal/*.csv` sort a `dates.sh` fájlba? Használja újra a `nano dates.sh` parancsot a fájl frissítéséhez. A mentéshez használja a `Ctrl` + `O`, a kilépéshez a `Ctrl` + `X` billentyűkombinációt."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/dates.sh').\
        has_code('cut -d *, *-f +1 +seasonal\/\*\.csv', incorrect_msg=msg)
)
```

***

```yaml
type: ConsoleExercise
key: 30a8fa953e
xp: 50
```

`@instructions`
A `dates.sh` fájl futtatásához használd a `bash` parancsot.

`@hint`
A fájl futtatásához használd a `bash filename` parancsot.

`@solution`
```{shell}
bash dates.sh

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
      has_code("dates.sh", incorrect_msg = 'Megadta a `dates.sh` fájlt?')
    )
  )
)
```

---

## Hogyan használhatom újra a csöveket?

```yaml
type: BulletConsoleExercise
key: da13667750
xp: 100
```

Egy parancsokkal teli fájlt ***shell szkriptnek**,
vagy röviden csak „szkriptnek" hívunk.
A szkripteknek nem kötelező `.sh` végződésű nevet adni,
de ebben a leckében ezt a szokást követjük,
hogy könnyebben megkülönböztesd, mely fájlok szkriptek.

A szkriptek csöveket is tartalmazhatnak.
Ha például az `all-dates.sh` a következő sort tartalmazza:

```{shell}
cut -d , -f 1 seasonal/*.csv | grep -v Date | sort | uniq
```

akkor:

```{shell}
bash all-dates.sh > dates.out
```

kinyeri az egyedi dátumokat a szezonális adatfájlokból,
és elmenti őket a `dates.out` fájlba.

`@pre_exercise_code`
```{python}
import shutil
shutil.copyfile('/solutions/teeth-start.sh', 'teeth.sh')
```

***

```yaml
type: ConsoleExercise
key: 6fae90f320
xp: 35
```

`@instructions`
A saját mappádban már elkészítettünk neked egy `teeth.sh` fájlt, amely néhány hiányos részt tartalmaz.
Nyisd meg a fájlt a Nanóval, és cseréld ki a két `____` helyőrzőt
`seasonal/*.csv`-re és `-c`-re, hogy a szkript kiírja, hányszor fordul elő
mindegyik fognév a `seasonal` könyvtár CSV-fájljaiban.

`@hint`
A fájl szerkesztéséhez használd a `nano teeth.sh` parancsot.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/teeth.sh ~

```

`@sct`
```{python}
msg="Kicserélte megfelelően az üres helyeket, hogy a `teeth.sh` fájlban szereplő parancs így nézzen ki: `cut -d , -f 2 seasonal/*.csv | grep -v Tooth | sort | uniq -c`? Használja ismét a `nano teeth.sh` parancsot a szükséges módosítások elvégzéséhez."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/teeth.sh').\
        has_code(r'cut\s+-d\s+,\s+-f\s+2\s+seasonal/\*\.csv\s+\|\s+grep\s+-v\s+Tooth\s+\|\s+sort\s+\|\s+uniq\s+-c', incorrect_msg=msg)
)
```

***

```yaml
type: ConsoleExercise
key: dcfccb51e2
xp: 35
```

`@instructions`
Futtasd le a `teeth.sh` fájlt a `bash` paranccsal, majd a `>` jellel irányítsd az eredményt a `teeth.out` fájlba.

`@hint`
Ne feledd, a `> teeth.out` résznek *azután* kell állnia, hogy a parancs, amely az eredményt előállítja.

`@solution`
```{shell}
# We need to use 'cp' below to satisfy our automated tests.
# You should only use the last line that runs 'bash'.
cp /solutions/teeth.sh .
bash teeth.sh > teeth.out

```

`@sct`
```{python}
msg="Helyesen irányította-e át a `bash teeth.sh` parancs eredményét a `teeth.out` fájlba a `>` jel segítségével?"
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    check_file('/home/repl/teeth.out').multi(
      has_code(r'31 canine', incorrect_msg=msg),
      has_code(r'17 wisdom', incorrect_msg=msg)
    ),
    multi(
      has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
      has_code("bash\s+teeth.sh", incorrect_msg = 'Futtatta a `teeth.sh` fájlt?'),
      has_code(">\s+teeth.out", incorrect_msg = 'Átirányította az eredményt a `teeth.out` fájlba?')
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: c8c9a11e3c
xp: 30
```

`@instructions`
Futtasd le a `cat teeth.out` parancsot, hogy megnézd az eredményt.

`@hint`
Ne feledd, beírhatod egy fájlnév első néhány karakterét, majd a Tab billentyűvel automatikusan kiegészítheted.

`@solution`
```{shell}
cat teeth.out

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("cat", incorrect_msg = 'Hívta a `cat` függvényt?'),
      has_code("teeth.out", incorrect_msg = 'Megadta a `teeth.out` fájlt?')
    )
  )
)
Ex().success_msg("Szép munka! Ez eleinte talán mesterkéltnek tűnhet, de az a jó benne, hogy lépésről lépésre automatizálod a munkafolyamatod egyes részeit. Ez adattudósként nagyon hasznos tud lenni!")
```

---

## Hogyan adhatok át fájlneveket a szkripteknek?

```yaml
type: BulletConsoleExercise
key: c2623b9c14
xp: 100
```

Egy olyan szkript, amely meghatározott fájlokat dolgoz fel, hasznos emlékeztetőül szolgál arra, hogy mit csináltál, de egy olyan szkript, amely bármilyen fájl feldolgozását lehetővé teszi, még hasznosabb.
Ehhez használhatod a `$@` speciális kifejezést (dollárjel, közvetlenül utána kukac),
amely azt jelenti: „a szkriptnek átadott összes parancssori paraméter".

Ha például a `unique-lines.sh` tartalma `sort $@ | uniq`, és a következőt futtatod:

```{shell}
bash unique-lines.sh seasonal/summer.csv
```

a parancsértelmező a `$@` helyére a `seasonal/summer.csv` szöveget helyettesíti, és egy fájlt dolgoz fel. Ha a következőt futtatod:

```{shell}
bash unique-lines.sh seasonal/summer.csv seasonal/autumn.csv
```

akkor két adatfájlt dolgoz fel, és így tovább.

_Emlékeztetőül: ha a Nanóban írt tartalmat el szeretnéd menteni, nyomd meg a `Ctrl` + `O` billentyűkombinációt a fájl kiírásához, majd az Entert a fájlnév megerősítéséhez, végül a `Ctrl` + `X` billentyűkombinációt a szerkesztőből való kilépéshez._

`@pre_exercise_code`
```{python}
import shutil
shutil.copyfile('/solutions/count-records-start.sh', 'count-records.sh')
```

***

```yaml
type: ConsoleExercise
key: 7a893623af
xp: 50
```

`@instructions`
Szerkeszd meg a `count-records.sh` szkriptet a Nanóval, és töltsd ki a két `____` helyőrzőt a `$@` és a `-l` (_a betű_) kifejezésekkel úgy, hogy a szkript megszámolja egy vagy több fájl sorainak számát,
az egyes fájlok első sora nélkül.

`@hint`
* A fájlnév szerkesztéséhez használd a `nano count-records.sh` parancsot.
* Ügyelj rá, hogy az `-l` _betűt_ add meg, ne az egyes számjegyet.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/count-records.sh ~

```

`@sct`
```{python}
msg="Kicserélte megfelelően az üres részeket, hogy a `count-records.sh` fájlban szereplő parancs így nézzen ki: `tail -q -n +2 $@ | wc -l`? Használja ismét a `nano count-records.sh` parancsot a szükséges módosítások elvégzéséhez."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/count-records.sh').\
        has_code('tail\s+-q\s+-n\s+\+2\s+\$\@\s+\|\s+wc\s+-l', incorrect_msg=msg)
)
```

***

```yaml
type: ConsoleExercise
key: d0da324516
xp: 50
```

`@instructions`
Futtasd a `count-records.sh` szkriptet a `seasonal/*.csv` fájlokon,
és irányítsd át a kimenetet a `num-records.out` fájlba a `>` jel segítségével.

`@hint`
Az átirányításhoz használd a `>` jelet.

`@solution`
```{shell}
bash count-records.sh seasonal/*.csv > num-records.out

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    check_file('/home/repl/num-records.out').has_code(r'92'),
    multi(
      has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
      has_code("bash\s+count-records.sh", incorrect_msg = 'Lefuttatta a `count-records.sh` fájlt?'),
      has_code("seasonal/\*", incorrect_msg = 'Megadta a feldolgozandó fájlokat a `seasonal/*` segítségével?'),
      has_code(">\s+num-records.out", incorrect_msg = 'Átirányította a kimenetet a `num-records.out` fájlba?')
    )
  )
)
Ex().success_msg("Szép munka! A héjprogramozási tudása egyre bővül!")
```

---

## Hogyan dolgozhatok fel egyetlen argumentumot?

```yaml
type: PureMultipleChoiceExercise
key: 4092cb4cda
xp: 50
```

A `$@` mellett a parancsértelmező lehetővé teszi, hogy a `$1`, `$2` stb. jelölésekkel hivatkozz egy-egy konkrét parancssori paraméterre.
Ezzel egyszerűbbnek vagy természetesebbnek ható parancsokat írhatsz, mint amilyeneket a shell önmagában kínál.
Például létrehozhatsz egy `column.sh` nevű szkriptet, amely egyetlen oszlopot választ ki egy CSV-fájlból,
ha a felhasználó első paraméterként megadja a fájlnevet, másodikként pedig az oszlopot:

```{shell}
cut -d , -f $2 $1
```

majd futtathatod a következőképpen:

```{shell}
bash column.sh seasonal/autumn.csv 1
```

Figyeld meg, hogy a szkript fordított sorrendben használja a két paramétert.

<hr>

A `get-field.sh` szkriptnek egy fájlnevet,
a kiválasztandó sor számát,
a kiválasztandó oszlop számát kell fogadnia bemenetként,
majd ki kell íratnia a CSV-fájl adott mezőjét. Például:

```
bash get-field.sh seasonal/summer.csv 4 2
```

ennek a `seasonal/summer.csv` fájl 4. sorának második mezőjét kell kiválasztania.
Az alábbi parancsok közül melyiket kellene elhelyezni a `get-field.sh` szkriptben ehhez?

`@hint`
Ne feledd, hogy a parancssori paraméterek számozása balról jobbra történik.

`@possible_answers`
- `head -n $1 $2 | tail -n 1 | cut -d , -f $3`
- [`head -n $2 $1 | tail -n 1 | cut -d , -f $3`]
- `head -n $3 $1 | tail -n 1 | cut -d , -f $2`
- `head -n $2 $3 | tail -n 1 | cut -d , -f $1`

`@feedback`
- Nem: ez a fájlnevet próbálná a `head` paranccsal kiválasztandó sorok számaként használni.
- Helyes!
- Nem: ez az oszlopszámot próbálná sorszámként használni, és fordítva.
- Nem: ez a mezőszámot próbálná fájlnévként használni, és fordítva.

---

## Hogyan végezhet el egy shell script sok mindent?

```yaml
type: TabConsoleExercise
key: 846bc70e9d
xp: 100
```

Az eddigi shell scriptjeink egyetlen parancsból vagy pipe-ból álltak, de egy script sok parancssort is tartalmazhat. Létrehozhatsz például egyet, amely megmondja, hány rekord van a legrövidebb és a leghosszabb adatfájlodban, vagyis megadja az adatkészleteid hosszának tartományát.

Ne feledd, hogy Nanóban a „másolás és beillesztés" úgy végezhető el, hogy a másolni kívánt sorhoz navigálsz, a `CTRL` + `K` billentyűkombinációval kivágod a sort, majd a `CTRL` + `U` billentyűkombinációt kétszer megnyomva beilleszted belőle két példányt.

_Emlékeztetőül: ahhoz, hogy elmentsd, amit Nanóban írtál, nyomd meg a `Ctrl` + `O` billentyűkombinációt a fájl kiírásához, majd az Entert a fájlnév megerősítéséhez, végül a `Ctrl` + `X` billentyűkombinációt a szerkesztőből való kilépéshez._

`@pre_exercise_code`
```{python}
import shutil
shutil.copyfile('/solutions/range-start-1.sh', 'range.sh')
```

***

```yaml
type: ConsoleExercise
key: a1e55487fb
xp: 25
```

`@instructions`
Nyisd meg a `range.sh` scriptet Nanóban,
és cseréld ki a két `____` helyőrzőt
`$@`-ra és `-v`-re,
hogy a script kiírja a parancssorban megadott összes fájl nevét és sorainak számát,
*anélkül*, hogy megjelenítené az összes fájl sorainak teljes számát.
(Ne próbáld kivonni a fejlécsorokat a fájlokból.)

`@hint`
A `wc -l $@` paranccsal megszámolhatod a sorokat a parancssorban megadott összes fájlban.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-1.sh range.sh

```

`@sct`
```{python}
msg="Kicserélte megfelelően az üres helyeket úgy, hogy a `range.sh` fájlban szereplő parancs `wc -l $@ | grep -v total` legyen? Használja ismét a `nano range.sh` parancsot a szükséges módosítások elvégzéséhez."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/range.sh').\
        has_code(r'wc\s+-l\s+\$@\s+\|\s+grep\s+-v\s+total', incorrect_msg=msg)
)
```

***

```yaml
type: ConsoleExercise
key: e8ece27fe7
xp: 25
```

`@instructions`
Nyisd meg újra Nanóban, és add hozzá a `sort -n`, majd a `head -n 1` parancsot ebben a sorrendben
a `range.sh` pipeline-jához,
hogy megjelenítse a neki átadott legrövidebb fájl nevét és sorainak számát.

`@hint`


`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-2.sh range.sh

```

`@sct`
```{python}
msg="Hozzáadta a `sort -n` és `head -n 1` parancsokat csővezetékekkel (pipe-okkal) a `range.sh` fájlhoz? Használja ismét a `nano range.sh` parancsot a szükséges módosítások elvégzéséhez."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/range.sh').\
        has_code(r'wc\s+-l\s+\$@\s+\|\s+grep\s+-v\s+total\s+\|\s+sort\s+-n\s+|\s+head\s+-n\s+1', incorrect_msg=msg)
)
```

***

```yaml
type: ConsoleExercise
key: a3b36a746e
xp: 25
```

`@instructions`
Ismét Nanóban adj hozzá egy második sort a `range.sh` fájlhoz, amely a legrövidebb mellett
a könyvtár *leghosszabb* fájljának nevét és rekordszámát is kiírja.
Ez a sor legyen a már megírt sor másolata,
de `sort -n -r` szerepeljen benne `sort -n` helyett.

`@hint`
Másold le az első sort, és módosítsd a rendezési sorrendet.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-3.sh range.sh

```

`@sct`
```{python}
msg1="Tartsa meg az első sort a `range.sh` fájlban: `wc -l $@ | grep -v total | sort -n | head -n 1`"
msg2="Lemásolta az első sort a `range.sh` fájlban, és végzett rajta egy apró módosítást? `sort -n -r` a `sort -n` helyett!"
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/range.sh').multi(
        has_code("wc -l $@ | grep -v total | sort -n | head -n 1", fixed=True, incorrect_msg = msg1),
        has_code(r'wc\s+-l\s+\$@\s+\|\s+grep\s+-v\s+total\s+\|\s+sort\s+-n\s+-r\s+|\s+head\s+-n\s+1', incorrect_msg=msg2)
    )
)
```

***

```yaml
type: ConsoleExercise
key: cba93a77c3
xp: 25
```

`@instructions`
Futtasd a scriptet a `seasonal` könyvtárban lévő fájlokon
a `seasonal/*.csv` mintával, amely az összes fájlra illeszkedik,
majd irányítsd át a kimenetet a `>` jellel
a saját könyvtáradban található `range.out` nevű fájlba.

`@hint`
A `bash range.sh` paranccsal futtathatod a scriptet, a `seasonal/*.csv` mintával adhatod meg a fájlokat, a `> range.out` résszel pedig átirányíthatod a kimenetet.

`@solution`
```{shell}
bash range.sh seasonal/*.csv > range.out

```

`@sct`
```{python}
msg="Átirányította-e helyesen a `bash range.sh seasonal/*.csv` parancs eredményét a `range.out` fájlba a `>` segítségével?"
Ex().multi(
has_cwd('/home/repl'),
multi(
has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
has_code("bash\s+range.sh", incorrect_msg = 'Lefuttatta a `range.sh` fájlt?'),
has_code("seasonal/\*", incorrect_msg = 'Megadta a feldolgozandó fájlokat a `seasonal/*` használatával?'),
has_code(">\s+range.out", incorrect_msg = 'Átirányította az eredményt a `range.out` fájlba?')
)
)

Ex().success_msg("Szépen halad! Lépjen tovább a következő gyakorlatra, ahol a ciklusok írásáról tanulhat!")
```

---

## Hogyan írhatok ciklusokat egy shell szkriptben?

```yaml
type: BulletConsoleExercise
key: 6be8ca6009
xp: 100
```

A shell szkriptek ciklusokat is tartalmazhatnak. Ezeket pontosvesszőkkel is megírhatod, vagy sortörésekkel tagolhatod pontosvessző nélkül, hogy olvashatóbbak legyenek:

```{shell}
# Print the first and last data records of each file.
for filename in $@
do
    head -n 2 $filename | tail -n 1
    tail -n 1 $filename
done
```

(Nem kötelező behúzni a parancsokat a cikluson belül, de ettől átláthatóbb lesz a kód.)

A szkript első sora egy **megjegyzés**, amely elárulja az olvasóknak, mit csinál a szkript. A megjegyzések a `#` karakterrel kezdődnek, és a sor végéig tartanak. A jövőbeli éned hálás lesz, ha minden általad írt szkripthez fűzöl egy ilyen rövid magyarázatot.

_Emlékeztetőül: a Nanóban írt szöveg mentéséhez nyomd meg a `Ctrl` + `O` billentyűkombinációt a fájl kiírásához, majd az Entert a fájlnév megerősítéséhez, végül a `Ctrl` + `X` billentyűkombinációt a szerkesztő bezárásához._

`@pre_exercise_code`
```{python}
import shutil
shutil.copyfile('/solutions/date-range-start.sh', '/home/repl/date-range.sh')
```

***

```yaml
type: ConsoleExercise
key: 8ca2adb6c4
xp: 35
```

`@instructions`
Töltsd ki a `date-range.sh` szkript helykitöltőit
a `$filename` (kétszer), a `head` és a `tail` használatával,
hogy kiírja egy vagy több fájl első és utolsó dátumát.

`@hint`
Ne feledd, a `$filename` segítségével kaphatod meg a ciklusváltozó aktuális értékét.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/date-range.sh date-range.sh

```

`@sct`
```{python}
msgpatt="A(z) `date-range.sh` fájlban módosította-e a ciklus %s sorát úgy, hogy az `%s` legyen? Használja a `nano date-range.sh` parancsot a módosításokhoz."
cmdpatt = 'cut -d , -f 1 $filename | grep -v Date | sort | %s -n 1'
msg1=msgpatt%('first', cmdpatt%'head')
msg2=msgpatt%('second', cmdpatt%'tail')
patt='cut\s+-d\s+,\s+-f\s+1\s+\$filename\s+\|\s+grep\s+-v\s+Date\s+\|\s+sort\s+\|\s+%s\s+-n\s+1'
patt1 = patt%'head'
patt2 = patt%'tail'
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/date-range.sh').multi(
        has_code(patt1, incorrect_msg=msg1),
        has_code(patt2, incorrect_msg=msg2)
    )
)
```

***

```yaml
type: ConsoleExercise
key: ec1271356d
xp: 35
```

`@instructions`
Futtasd le a `date-range.sh` szkriptet mind a négy szezonális adatfájlon úgy, hogy a `seasonal/*.csv` kifejezéssel illeszted a fájlneveket.

`@hint`
A helyettesítő karakteres kifejezésnek a könyvtár nevével kell kezdődnie.

`@solution`
```{shell}
bash date-range.sh seasonal/*.csv

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
      has_code("bash\s+date-range.sh", incorrect_msg = 'Lefuttatta a `date-range.sh` fájlt?'),
      has_code("seasonal/\*", incorrect_msg = 'Megadta a feldolgozandó fájlokat a `seasonal/*` használatával?')
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: 0323c7d68d
xp: 30
```

`@instructions`
Futtasd le a `date-range.sh` szkriptet mind a négy szezonális adatfájlon úgy, hogy a `seasonal/*.csv` kifejezéssel illeszted a fájlneveket, majd irányítsd a kimenetét a `sort` parancsba, hogy lásd: a saját szkriptjeid ugyanúgy használhatók, mint a Unix beépített parancsai.

`@hint`
Használd ugyanazt a helyettesítő karakteres kifejezést, amit korábban is használtál.

`@solution`
```{shell}
bash date-range.sh seasonal/*.csv | sort

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("bash", incorrect_msg = 'Meghívta a `bash` parancsot?'),
      has_code("bash\s+date-range.sh", incorrect_msg = 'Futtatta a `date-range.sh` fájlt?'),
      has_code("seasonal/\*", incorrect_msg = 'Megadta a feldolgozandó fájlokat a `seasonal/*` segítségével?'),
      has_code("|", incorrect_msg = 'Továbbította a szkript kimenetét a `sort` parancsnak egy pipe segítségével?'),
      has_code("sort", incorrect_msg = 'Meghívta a `sort` parancsot?')
    )
  )
)
Ex().success_msg("Lenyűgöző! Figyelje meg, mennyire jól összeilleszthető mindaz, amit eddig megtanultunk.")
```

---

## Mi történik, ha nem adok meg fájlnevet?

```yaml
type: MultipleChoiceExercise
key: 8a162c4d54
xp: 50
```

Shell szkriptekben (és interaktív parancsok esetén) gyakori hiba, hogy a fájlneveket rossz helyre írjuk.
Ha ezt írod be:

```{shell}
tail -n 3
```

akkor mivel a `tail` nem kapott fájlnevet, a billentyűzetről vár bemenetet.
Ez azt jelenti, hogy ha ezt írod be:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

akkor a `tail` kiírja a `somefile.txt` utolsó három sorát,
de a `head` örökké a billentyűzetről érkező bemenetre vár,
mivel nem kapott fájlnevet, és nincs előtte semmi a csővezetékben.

<hr>

Tegyük fel, hogy véletlenül ezt írod be:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

Mit kell ezután tenned?

`@possible_answers`
- Várj 10 másodpercet, amíg a `head` túllépi az időkorlátot.
- Írd be, hogy `somefile.txt`, majd nyomj Entert, hogy bemenetet adj a `head`-nek.
- Használd a `Ctrl` + `C` billentyűkombinációt a futó `head` program leállításához.

`@hint`
Mit csinál a `head`, ha nem kap fájlnevet, és nincs előtte semmi a csővezetékben?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
a1 = 'Nem, a parancsok nem futnak le időtúllépéssel.'
a2 = 'Nem, ez azt eredményezi, hogy a `head` a `somefile.txt` szöveget fogja feldolgozni, de utána várakozni fog további bemenetre.'
a3 = "Igen! A `Ctrl` + `C` billentyűkombinációt kell használnod egy futó program leállításához. Ezzel véget ért ez a bevezető kurzus! Ha szeretnél többet megtudni a parancssori eszközökről, mindenképp ajánljuk, hogy végezd el ingyenes Git bevezető kurzusunkat!"
Ex().has_chosen(3, [a1, a2, a3])
```
