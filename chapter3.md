---
title: Eszközök kombinálása
description: >-
  Az Unix shell igazi ereje nem az egyes parancsokban rejlik, hanem abban, hogy
  milyen könnyen kombinálhatók új feladatok elvégzéséhez. Ebben a fejezetben
  megtanulod, hogyan használd ki ezt az erőt a kívánt adatok kiválasztásához, és
  megismered az értékek rendezésére és az ismétlődések eltávolítására szolgáló
  parancsokat is.
lessons:
  - nb_of_exercises: 12
    title: Hogyan menthetem egy parancs kimenetét fájlba?
---

## Hogyan menthetem egy parancs kimenetét fájlba?

```yaml
type: ConsoleExercise
key: 07a427d50c
xp: 100
```

Az eddig megismert eszközök mindegyike lehetővé teszi, hogy megadj egy bemeneti fájlt.
A legtöbbjüknél nincs lehetőség kimeneti fájl megadására, mert nincs is rá szükségük.
Ehelyett **átirányítással** bármelyik parancs kimenetét elmentheted, ahova csak akarod.
Ha lefuttatod ezt a parancsot:

```{shell}
head -n 5 seasonal/summer.csv
```

akkor a nyári adatok első 5 sora megjelenik a képernyőn.
Ha viszont ezt a parancsot futtatod:

```{shell}
head -n 5 seasonal/summer.csv > top.csv
```

akkor semmi sem jelenik meg a képernyőn.
Ehelyett a `head` kimenete egy új, `top.csv` nevű fájlba kerül.
Ennek a fájlnak a tartalmát a `cat` segítségével nézheted meg:

```{shell}
cat top.csv
```

A nagyobb-jel `>` megmondja a shellnek, hogy irányítsa át a `head` kimenetét egy fájlba.
Ez nem a `head` parancs része, hanem minden olyan shell paranccsal működik, amely kimenetet hoz létre.

`@instructions`
Kombináld a `tail` parancsot átirányítással, hogy a `seasonal/winter.csv` utolsó 5 sorát elmentsd egy `last.csv` nevű fájlba.

`@hint`
Használd a `tail -n 5` parancsot az utolsó 5 sor lekéréséhez.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
tail -n 5 seasonal/winter.csv > last.csv
```

`@sct`
```{python}
patt = "A(z) `%s` sornak szerepelnie kellene a `last.csv` fájlban, de nem szerepel. Irányítsd át a `tail -n 5 seasonal/winter.csv` parancs kimenetét a `last.csv` fájlba a `>` jellel."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/last.csv').multi(
        check_not(has_code('2017-07-01,incisor'), incorrect_msg='A `last.csv` fájlban túl sok sor van. Használtad a `-n 5` jelzőt a `tail` paranccsal?'),
        has_code('2017-07-17,canine', incorrect_msg=patt%'2017-07-17,canine'),
        has_code('2017-08-13,canine', incorrect_msg=patt%'2017-08-13,canine')
    )
)
Ex().success_msg("Szép munka! Gyakoroljunk még egy kicsit!")
```

---

## Hogyan használhatom egy parancs kimenetét bemenetként?

```yaml
type: BulletConsoleExercise
key: f47d337593
xp: 100
```

Tegyük fel, hogy egy fájl közepéről szeretnél sorokat kinyerni.
Pontosabban, tegyük fel, hogy az egyik adatfájlunk 3–5. sorát szeretnéd megkapni.
Kezdhetjük azzal, hogy a `head` paranccsal kinyerjük az első 5 sort,
és átirányítjuk egy fájlba,
majd a `tail` paranccsal kiválasztjuk az utolsó 3 sort:

```{shell}
head -n 5 seasonal/winter.csv > top.csv
tail -n 3 top.csv
```

Egy gyors ellenőrzéssel megbizonyosodhatunk arról, hogy ez az eredeti fájl 3–5. sora,
hiszen ez az első 5 sor utolsó 3 sora.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 35bbb5520e
xp: 50
```

`@instructions`
Válaszd ki a `seasonal/winter.csv` fájl utolsó két sorát,
és mentsd el egy `bottom.csv` nevű fájlba.

`@hint`
A sorok kiválasztásához használd a `tail` parancsot, az eredmény átirányításához pedig a `>` jelet.

`@solution`
```{shell}
tail -n 2 seasonal/winter.csv > bottom.csv

```

`@sct`
```{python}
patt="A(z) `%s` sornak szerepelnie kell a `bottom.csv` fájlban, de nem szerepel benne. Irányítsa át a `tail -n 2 seasonal/winter.csv` kimenetét a `bottom.csv` fájlba a `>` jellel."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').multi(
        check_not(has_code('2017-08-11,bicuspid'), incorrect_msg = 'A `bottom.csv` fájl túl sok sort tartalmaz. Használta a `-n 2` jelzőt a `tail` paranccsal?'),
        has_code('2017-08-11,wisdom', incorrect_msg=patt%"2017-08-11,wisdom"),
        has_code('2017-08-13,canine', incorrect_msg=patt%"2017-08-13,canine")
    )
)
```

***

```yaml
type: ConsoleExercise
key: c94d3936a7
xp: 50
```

`@instructions`
Válaszd ki a `bottom.csv` fájl első sorát,
hogy megkapd az eredeti fájl utolsó előtti sorát.

`@hint`
A kívánt sor kiválasztásához használd a `head` parancsot.

`@solution`
```{shell}
head -n 1 bottom.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').has_code('2017-08-11,wisdom', incorrect_msg="Valami nincs rendben a(z) `bottom.csv` fájllal. Ügyeljen rá, hogy ne módosítsa azt!"),
    has_expr_output(strict=True, incorrect_msg="Helyesen használta a `head` parancsot a(z) `bottom.csv` fájlon? Ügyeljen arra, hogy a `-n` jelzőt megfelelően használja.")
)

Ex().success_msg("Szép munka! Lépjen a következő gyakorlatra, hogy megismerje a parancsok kombinálásának jobb módjait.")
```

---

## Mi a jobb módja a parancsok kombinálásának?

```yaml
type: ConsoleExercise
key: b36aea9a1e
xp: 100
```

Az átirányítás használatának a parancsok kombinálására két hátránya van:

1. Rengeteg köztes fájlt hagy maga után (például a `top.csv`-t).
2. A végeredményt létrehozó parancsok szétszóródnak az előzmények több sorában.

A shell kínál egy másik eszközt is, amely egyszerre oldja meg mindkét problémát: ez a **pipe** (csővezeték).
Most is kezdd a `head` futtatásával:

```{shell}
head -n 5 seasonal/summer.csv
```

Ahelyett, hogy a `head` kimenetét fájlba küldenéd,
adj hozzá egy függőleges vonalat és a `tail` parancsot, fájlnév *nélkül*:

```{shell}
head -n 5 seasonal/summer.csv | tail -n 3
```

A pipe szimbólum arra utasítja a shellt, hogy a bal oldali parancs kimenetét használja a jobb oldali parancs bemeneteként.

`@instructions`
Használd a `cut` parancsot, hogy kiválaszd a vesszővel tagolt `seasonal/summer.csv` fájl 2. oszlopában található összes fog nevét, majd pipe-pal továbbítsd az eredményt a `grep` parancsnak, fordított találati móddal, hogy kizárd a „Tooth" szót tartalmazó fejléc sort. *A `cut` és a `grep` parancsot részletesen a 2. fejezet 8., illetve 11. gyakorlatában ismertettük.*

`@hint`
- A parancs első része a `cut -d field_delimiter -f column_number filename` formát követi.
- A parancs második része a `grep -v thing_to_match` formát követi.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg = 'Átirányította a `cut -d , -f 2 seasonal/summer.csv` parancs eredményét a `grep -v Tooth` parancsba a `|` segítségével?'),
    check_not(has_output("Tooth"), incorrect_msg = 'Kizárta a `"Tooth"` fejlécsort a `grep` segítségével?')
)
Ex().success_msg("Tökéletes csövezés! Lehet, hogy most használta először a `|` jelet, de biztosan nem ez lesz az utolsó alkalom!")
```

---

## Hogyan kombinálhatok több parancsot?

```yaml
type: ConsoleExercise
key: b8753881d6
xp: 100
```

Tetszőleges számú parancsot összekapcsolhatsz egymás után.
Például
ez a parancs:

```{shell}
cut -d , -f 1 seasonal/spring.csv | grep -v Date | head -n 10
```

a következőket teszi:

1. kiválasztja a tavaszi adatok első oszlopát;
2. eltávolítja a „Date" szót tartalmazó fejlécsort; majd
3. kiválasztja a tényleges adatok első 10 sorát.

`@instructions`
Az előző gyakorlatban a következő paranccsal választottad ki a `seasonal/summer.csv` fájl 2. oszlopából az összes fogtípus nevét:

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

Bővítsd ki ezt a parancssort egy `head` paranccsal, hogy csak a legelső fogtípus nevét válaszd ki.

`@hint`
Másold be az útmutatóban szereplő kódot, fűzz hozzá egy csővezetéket, majd hívd meg a `head` parancsot a `-n` kapcsolóval.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth | head -n 1
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    # for some reason has_expr_output with strict=True does not work here...
    has_output('^\s*canine\s*$', incorrect_msg = "Használta a `|` jelet a folyamat kiterjesztéséhez egy `head` paranccsal? Győződjön meg róla, hogy a `-n` kapcsolót helyesen állította be."),
    # by coincidence, tail -n 1 returns the same as head -n 1, so check that head was called
    has_code("head", "Használta a `|` jelet a folyamat kiterjesztéséhez egy `head` paranccsal?")
)
Ex().success_msg("Remek láncolás! Több parancs összekapcsolásával hatékony adatfeldolgozási folyamatokat építhet fel.")
```

---

## Hogyan számolhatom meg egy fájl rekordjait?

```yaml
type: ConsoleExercise
key: ae6a48d6aa
xp: 100
```

A `wc` parancs (a „word count", azaz szószámlálás rövidítése) kiírja egy fájl karaktereinek (**c**haracters), szavainak (**w**ords) és sorainak (**l**ines) számát.
A `-c`, `-w` vagy `-l` kapcsolóval elérheted, hogy csak ezek közül az egyiket írja ki.

`@instructions`
Számold meg, hány rekordnak van 2017 júliusára eső dátuma (`2017-07`) a `seasonal/spring.csv` fájlban. 
- Ehhez használj `grep`-et egy részleges dátummal a sorok kiválasztásához, majd az eredményt csővel továbbítsd a `wc` parancsnak a megfelelő kapcsolóval, hogy megszámold a sorokat.

`@hint`
- Használd a `head seasonal/spring.csv` parancsot, hogy felidézd a dátum formátumát.
- A parancs első része ilyen formájú: `grep thing_to_match filename`.
- A `|` cső után hívd meg a `wc` parancsot a `-l` kapcsolóval.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
grep 2017-07 seasonal/spring.csv | wc -l
```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(strict=True),
    multi(
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("2017-07", incorrect_msg = "Rákeresett a `2017-07`-re?"),
      has_code("seasonal/spring.csv", incorrect_msg = "A `seasonal/spring.csv` fájlban keresett?"),
      has_code("|", incorrect_msg = "Továbbította a kimenetet a `wc` parancsnak a `|` segítségével?"),      
      has_code("wc", incorrect_msg = "Meghívta a `wc` parancsot?"),
      has_code("-l", incorrect_msg = "Megszámolta a sorokat a `-l` kapcsolóval?")
    )
  )
)
Ex().success_msg("Gondos számolás! Annak meghatározása, hogy mennyi adattal rendelkezik, remek első lépés minden adatelemzésben.")
```

---

## Hogyan adhatok meg egyszerre több fájlt?

```yaml
type: ConsoleExercise
key: 602d47e70c
xp: 100
```

A legtöbb shell-parancs több fájlon is működik, ha egyszerre több fájlnevet adsz meg neki.
Például így kérheted le egyszerre az összes szezonális adatfájl első oszlopát:

```{shell}
cut -d , -f 1 seasonal/winter.csv seasonal/spring.csv seasonal/summer.csv seasonal/autumn.csv
```

Sok fájl nevének újra és újra begépelése viszont rossz ötlet: időt pazarolsz, és előbb-utóbb vagy kihagysz egy fájlt, vagy duplán megadod valamelyiket.
Hogy ezt elkerüld, a shell lehetővé teszi, hogy **helyettesítő karakterekkel** (wildcard) egyetlen kifejezéssel adj meg egy listát a fájlokról.
A leggyakoribb helyettesítő karakter a `*`,
ami azt jelenti: „nulla vagy több karakter illesztése".
Ennek segítségével a fenti `cut` parancsot lerövidíthetjük így:

```{shell}
cut -d , -f 1 seasonal/*
```

vagy így:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

`@instructions`
Írj egyetlen `head` parancsot, amely lekéri a `seasonal/spring.csv` és a `seasonal/summer.csv` fájlok első három sorát, összesen hat sornyi adatot, de *ne* az őszi vagy a téli adatfájlokból.
Használj helyettesítő karaktert ahelyett, hogy kiírnád a fájlok nevét teljes egészében.

`@hint`
- A parancs felépítése: `head -n number_of_lines filename_pattern`.
- Az `a` könyvtárban lévő, `b` betűvel kezdődő fájlokat például az `a/b*` mintával illesztheted.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
head -n 3 seasonal/s* # ...or seasonal/s*.csv, or even s*/s*.csv
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg = "A `seasonal/s*` segéddel kiválaszthatod a `seasonal/spring.csv` és `seasonal/summer.csv` fájlokat. Ügyelj arra, hogy a `-n` kapcsolóval csak az egyes fájlok első három sorát add meg!"),
    check_not(has_output('==> seasonal/autumn.csv <=='), incorrect_msg = "Ne add meg a `seasonal/autumn.csv` kimenetét. A `seasonal/s*` segítségével kiválaszthatod a `seasonal/spring.csv` és `seasonal/summer.csv` fájlokat"),
    check_not(has_output('==> seasonal/winter.csv <=='), incorrect_msg = "Ne add meg a `seasonal/winter.csv` kimenetét. A `seasonal/s*` segítségével kiválaszthatod a `seasonal/spring.csv` és `seasonal/summer.csv` fájlokat")
)
Ex().success_msg("Remek helyettesítőkarakter-használat! Ez még fontosabbá válik, ha a könyvtárad több száz vagy több ezer fájlt tartalmaz.")
```

---

## Milyen egyéb helyettesítő karaktereket használhatok?

```yaml
type: PureMultipleChoiceExercise
key: f8feeacd8c
xp: 50
```

A shell más helyettesítő karaktereket is ismer,
bár ezeket ritkábban használjuk:

- A `?` egyetlen karakterre illeszkedik, így a `201?.txt` illeszkedik a `2017.txt`-re vagy a `2018.txt`-re, de a `2017-01.txt`-re nem.
- A `[...]` a szögletes zárójelben felsorolt karakterek bármelyikére illeszkedik, így a `201[78].txt` illeszkedik a `2017.txt`-re vagy a `2018.txt`-re, de a `2016.txt`-re nem.
- A `{...}` a kapcsos zárójelben vesszővel elválasztott minták bármelyikére illeszkedik, így a `{*.txt, *.csv}` illeszkedik bármely olyan fájlra, amelynek neve `.txt`-re vagy `.csv`-re végződik, de nem illeszkedik azokra, amelyek neve `.pdf`-re végződik.

<hr/>

Melyik kifejezés illeszkedik a `singh.pdf`-re és a `johel.txt`-re, de *nem* illeszkedik a `sandhu.pdf`-re vagy a `sandhu.txt`-re?

`@hint`
Illeszd rá sorban az egyes kifejezéseket az egyes fájlnevekre.

`@possible_answers`
- `[sj]*.{.pdf, .txt}`
- `{s*.pdf, j*.txt}`
- `[singh,johel]{*.pdf, *.txt}`
- [`{singh.pdf, j*.txt}`]

`@feedback`
- Nem: a `.pdf` és a `.txt` nem fájlnevek.
- Nem: ez illeszkedik a `sandhu.pdf`-re is.
- Nem: a szögletes zárójelben lévő kifejezés csak egyetlen karakterre illeszkedik, nem egész szavakra.
- Helyes!

---

## Hogyan rendezhetem sorba a szöveg sorait?

```yaml
type: ConsoleExercise
key: f06d9e310e
xp: 100
```

Ahogy a neve is sugallja,
a `sort` parancs sorba rendezi az adatokat.
Alapértelmezés szerint ezt növekvő ábécésorrendben teszi,
de a `-n` és `-r` kapcsolókkal számok szerint rendezhetsz, illetve megfordíthatod a kimenet sorrendjét,
a `-b` kapcsoló a kezdő szóközöket hagyja figyelmen kívül,
a `-f` kapcsoló pedig azt jelzi, hogy **f**igyelmen kívül kell hagyni a kis- és nagybetűk közti különbséget.
A csővezetékek gyakran használják a `grep` parancsot a nem kívánt rekordok eltávolítására,
majd a `sort` parancsot a megmaradt rekordok sorba rendezésére.

`@instructions`
Emlékszel még a `cut` és a `grep` kombinációjára, amivel kiválasztottuk a fogak nevét a `seasonal/summer.csv` fájl 2. oszlopából?

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

Ebből a receptből kiindulva rendezd csökkenő ábécésorrendbe a `seasonal/winter.csv` fájlban (nem a `summer.csv`-ben) szereplő fogak neveit. Ehhez bővítsd a csővezetéket egy `sort` lépéssel.

`@hint`
Másold be az útmutatóban szereplő parancsot, változtasd meg a fájlnevet, fűzz hozzá egy csővezetéket, majd hívd meg a `sort` parancsot a `-r` kapcsolóval.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth | sort -r
```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(strict=True),
    multi(
      has_code("cut", incorrect_msg = "Meghívta a `cut` parancsot?"),
      has_code("-d", incorrect_msg = "Megadta a mezőhatárolót a `-d` kapcsolóval?"),
      has_code("seasonal/winter.csv", incorrect_msg = "Lekérte az adatokat a `seasonal/winter.csv` fájlból?"),
      has_code("|", incorrect_msg = "Összekötötte csővezetékkel (`|`) a `cut`, `grep` és `sort` parancsokat?"),      
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("-v", incorrect_msg = "Megfordította a találatot a `-v` kapcsolóval?"),
      has_code("Tooth", incorrect_msg = "Rákeresett a `Tooth` szóra?"),
      has_code("sort", incorrect_msg = "Meghívta a `sort` parancsot?"),
      has_code("-r", incorrect_msg = "Megfordította a rendezési sorrendet a `-r` kapcsolóval?")
    )
  )
)
Ex().success_msg("Sikerült a rendezés! A `sort` parancsnak sokféle felhasználása van. Például, ha a `sort -n` parancsot a `head` parancshoz csövezi, megmutatja a legnagyobb értékeket.")
```

---

## Hogyan távolíthatom el az ismétlődő sorokat?

```yaml
type: ConsoleExercise
key: ed77aed337
xp: 100
```

A `sort` mellett gyakran használt másik parancs a `uniq`,
aminek az a feladata, hogy eltávolítsa az ismétlődő sorokat.
Pontosabban,
csak az *egymás melletti* ismétlődő sorokat távolítja el.
Ha egy fájl a következőket tartalmazza:

```
2017-07-03
2017-07-03
2017-08-03
2017-08-03
```

akkor a `uniq` a következőt adja eredményül:

```
2017-07-03
2017-08-03
```

de ha ez a tartalma:

```
2017-07-03
2017-08-03
2017-07-03
2017-08-03
```

akkor a `uniq` mind a négy sort kiírja.
Ennek az az oka, hogy a `uniq` úgy lett megtervezve, hogy nagyon nagy fájlokkal is tudjon dolgozni.
Ahhoz, hogy a nem egymás melletti ismétlődő sorokat is eltávolítsa,
a teljes fájlt a memóriában kellene tartania
(vagy legalább
minden eddig látott egyedi sort).
Azzal, hogy csak az egymás melletti ismétlődéseket távolítja el,
elég, ha csak a legutóbb látott egyedi sort tartja a memóriában.

`@instructions`
Írj egy csővezetéket, ami a következőket végzi el:

- kinyeri a `seasonal/winter.csv` fájl második oszlopát,
- eltávolítja a „Tooth" szót az eredményből, hogy csak a fogak nevei jelenjenek meg,
- rendezi az eredményt úgy, hogy egy adott fog nevének összes előfordulása egymás mellé kerüljön; és
- minden fognevet egyszer jelenít meg, az előfordulások számával együtt.

A csővezeték eleje megegyezik az előző gyakorlatéval:

```
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth
```

Egészítsd ki egy `sort` paranccsal, és használj `uniq -c` parancsot, hogy az egyedi sorokat az előfordulásuk számával együtt jelenítsd meg, a `uniq` és `wc` páros helyett.

`@hint`
Másold be a parancsot az útmutatóból, irányítsd a `sort` parancshoz jelzők nélkül, majd irányítsd tovább a `uniq` parancshoz egy `-c` kapcsolóval.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth | sort | uniq -c
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_correct(
        has_expr_output(),
        multi(
            has_code('cut\s+-d\s+,\s+-f\s+2\s+seasonal/winter.csv\s+\|\s+grep\s+-v\s+Tooth',
                     incorrect_msg="Ebből a parancsból kellene kiindulnod: `cut -d , -f 2 seasonal/winter.csv | grep -v Tooth`. Most bővítsd ki!"),
            has_code('\|\s+sort', incorrect_msg="Kibővítette a parancsot a `| sort` résszel?"),
            has_code('\|\s+uniq', incorrect_msg="Kibővítette a parancsot a `| uniq` résszel?"),
            has_code('-c', incorrect_msg="Beillesztette a számlálást a `-c` kapcsolóval?")
        )
    )
)
Ex().success_msg("Nagyszerű! Miután ennyit dolgoztunk a csővezetékkel, jó lenne, ha el tudnánk tárolni az eredményt, nem igaz?")
```

---

## Hogyan menthetem el egy csővezeték kimenetét?

```yaml
type: MultipleChoiceExercise
key: 4115aa25b2
xp: 50
```

A shell lehetővé teszi, hogy átirányítsuk egy csővezetékbe kapcsolt parancssorozat kimenetét:

```{shell}
cut -d , -f 2 seasonal/*.csv | grep -v Tooth > teeth-only.txt
```

A `>` jelnek azonban a csővezeték végén kell szerepelnie:
ha megpróbáljuk középen használni, mint itt:

```{shell}
cut -d , -f 2 seasonal/*.csv > teeth-only.txt | grep -v Tooth
```

akkor a `cut` teljes kimenete a `teeth-only.txt` fájlba kerül,
így semmi sem marad a `grep` számára,
és az örökre bemenetre vár.

<hr>

Mi történik, ha az átirányítást a csővezeték elejére tesszük, mint itt:

```{shell}
> result.txt head -n 3 seasonal/winter.csv
```

`@possible_answers`
- [A parancs kimenete a szokásos módon átirányításra kerül a fájlba.]
- A shell hibaként jelzi.
- A shell örökre bemenetre vár.

`@hint`
Próbáld ki a parancssorban!

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(1, ['Helyes!', 'Nem; a shell valójában képes ezt végrehajtani.', 'Nem; a shell valójában képes ezt végrehajtani.'])
```

---

## Hogyan állíthatok le egy futó programot?

```yaml
type: ConsoleExercise
key: d1694dbdcd
xp: 100
```

Az eddig futtatott parancsok és szkriptek mind gyorsan lefutottak,
de egyes feladatok elvégzése perceket, órákat vagy akár napokat is igénybe vehet.
Az is előfordulhat, hogy tévedésből egy átirányítást helyezel egy csővezeték közepére,
aminek hatására a program leáll, és nem reagál.
Ha úgy döntesz, hogy nem szeretnéd tovább futtatni a programot,
a `Ctrl` + `C` billentyűkombinációval leállíthatod.
Ezt a Unix dokumentációjában gyakran `^C` formában jelölik;
érdemes megjegyezni, hogy a „c" lehet kisbetű is.

`@instructions`
Futtasd a következő parancsot:

```{shell}
head
```

argumentumok nélkül (így a program vár egy olyan bemenetre, ami sosem érkezik meg),
majd állítsd le a `Ctrl` + `C` billentyűkombinációval.

`@hint`
Egyszerűen gépeld be, hogy head, nyomj Entert, majd a `Ctrl` + `C` billentyűkombinációval lépj ki a futó programból.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
# Simply type head, hit Enter and exit the running program with `Ctrl` + `C`.
```

`@sct`
```{python}
Ex().has_code(r'\s*head\s*', fixed=False, incorrect_msg="Használta a `head` függvényt?")
```

---

## Zárásként

```yaml
type: BulletConsoleExercise
key: 659d3caa48
xp: 100
```

Zárásként
készíts egy csővezetéket (pipeline), amellyel kiderítheted, hány rekord található a legrövidebb szezonális adatfájlban.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: b1f9c8ff84
xp: 35
```

`@instructions`
Használd a `wc` parancsot a megfelelő paraméterekkel, hogy listázd az összes szezonális adatfájl sorainak számát.
(Használj helyettesítő karaktert a fájlnevekhez, ahelyett hogy mindet kézzel begépelnéd.)

`@hint`
Használd a `-l` kapcsolót, hogy csak a sorokat listázza, és a `*` jelet a fájlnevek illesztéséhez.

`@solution`
```{shell}
wc -l seasonal/*.csv

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(strict=True),
    multi(
      has_code("wc", incorrect_msg = "Meghívta a `wc` parancsot?"),
      has_code("-l", incorrect_msg = "Megszámolta a sorok számát a `-l` kapcsolóval?"),
      has_code("seasonal/\*", incorrect_msg = "Lekérte az adatokat az összes `seasonal/*` fájlból?")
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: 7f94acc679
xp: 35
```

`@instructions`
Adj hozzá egy újabb parancsot az előzőhöz egy cső (pipe) segítségével, hogy eltávolítsd a „total" szót tartalmazó sort.

`@hint`


`@solution`
```{shell}
wc -l seasonal/*.csv | grep -v total

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(strict=True),
    multi(
      has_code("wc", incorrect_msg = "Meghívta a `wc` parancsot?"),
      has_code("-l", incorrect_msg = "Megszámolta a sorok számát a `-l` kapcsolóval?"),
      has_code("seasonal/\*", incorrect_msg = "Lekérdezte az adatokat az összes `seasonal/*` fájlból?"),
      has_code("|", incorrect_msg = "Átirányította a kimenetet a `wc`-ből a `grep`-be a `|` segítségével?"),      
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("-v", incorrect_msg = "Megfordította a találatot a `-v` kapcsolóval?"),
      has_code("total", incorrect_msg = "Rákeresett a `total` szóra?")
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: c5f55bff6b
xp: 30
```

`@instructions`
Adj hozzá még két lépést a csővezetékhez a `sort -n` és a `head -n 1` használatával, hogy megtaláld a legkevesebb sort tartalmazó fájlt.

`@hint`
- Használd a `sort` `-n` kapcsolóját a numerikus rendezéshez.
- Használd a `head` `-n` kapcsolóját, hogy csak 1 sort tarts meg.

`@solution`
```{shell}
wc -l seasonal/*.csv | grep -v total | sort -n | head -n 1

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(strict=True),
    multi(
      has_code("wc", incorrect_msg = "Meghívta a `wc` parancsot?"),
      has_code("-l", incorrect_msg = "Megszámolta a sorok számát a `-l` használatával?"),
      has_code("seasonal/\*", incorrect_msg = "Lekérte az adatokat az összes `seasonal/*` fájlból?"),
      has_code("|", incorrect_msg = "Átvezette az adatokat a `wc`-ből a `grep`-be, majd a `sort`-ba, majd a `head`-be a `|` használatával?"),      
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("-v", incorrect_msg = "Megfordította az egyezést a `-v` használatával?"),
      has_code("total", incorrect_msg = "Rákeresett a `total` szóra?"),
      has_code("sort", incorrect_msg = "Meghívta a `sort` parancsot?"),
      has_code("-n", incorrect_msg = "Megadta a megtartandó sorok számát a `-n` használatával?"),
      has_code("1", incorrect_msg = "Megadta, hogy 1 sort kell megtartani a `-n 1` használatával?")
    )
  )
)
Ex().success_msg("Remek! Kiderült, hogy az `autumn.csv` a legkevesebb sort tartalmazó fájl. Siessen a 4. fejezetre, hogy többet tudjon meg a kötegelt feldolgozásról!")
```
