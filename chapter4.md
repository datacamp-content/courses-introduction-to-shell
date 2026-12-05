---
title: Kötegelt feldolgozás
description: >-
  A legtöbb shell parancs egyszerre több fájlt is feldolgoz. Ebben a fejezetben
  megtanulod, hogyan érd el ugyanezt a saját pipeline-jaidban is. Közben azt is
  megnézzük, hogyan tárolja a shell az információkat változók segítségével.
lessons:
  - nb_of_exercises: 10
    title: Hogyan tárolja a shell az információkat?
---

## Hogyan tárolja az információkat a shell?

```yaml
type: MultipleChoiceExercise
key: e4d5f4adea
xp: 50
```

A shell, más programokhoz hasonlóan, változókban tárolja az információkat.
Ezek közül néhányat **környezeti változóknak** nevezünk, és ezek mindig elérhetők.
A környezeti változók nevét hagyományosan nagybetűkkel írjuk,
az alábbi táblázatban pedig néhány gyakran használt példát láthatsz.

| Változó | Cél                                | Érték                  |
|---------|-------------------------------------|-------------------------|
| `HOME`  | A felhasználó saját könyvtára       | `/home/repl`            |
| `PWD `  | Az aktuális munkakönyvtár           | Megegyezik a `pwd` parancs eredményével |
| `SHELL` | A használt shell program            | `/bin/bash`             |
| `USER`  | A felhasználó azonosítója           | `repl`                  |

A teljes (meglehetősen hosszú) lista megjelenítéséhez írd be a `set` parancsot a shellbe.

<hr>

Használd a `set` és a `grep` parancsokat egy pipe-pal összekötve, hogy megjelenítsd a `HISTFILESIZE` értékét,
amely meghatározza, hány régi parancsot tárol a parancstörténeted.
Mi az értéke?

`@possible_answers`
- 10
- 500
- [2000]
- A változó nem létezik.

`@hint`
A szükséges sor megjelenítéséhez használd a `set | grep HISTFILESIZE` parancsot.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nem: a shell ennél több előzményt rögzít."
err2 = "Nem: a shell ennél több előzményt rögzít."
correct3 = "Helyes: a shell alapértelmezés szerint 2000 régi parancsot ment el ezen a rendszeren."
err4 = "Nem: a(z) `HISTFILESIZE` változó ott van."
Ex().has_chosen(3, [err1, err2, correct3, err4])
```

---

## Hogyan írathatom ki egy változó értékét?

```yaml
type: ConsoleExercise
key: afae0f33a7
xp: 100
```

Egy egyszerűbb módja annak, hogy megtudd egy változó értékét, az `echo` nevű parancs használata, amely kiírja az argumentumait. Ha ezt írod be:

```{shell}
echo hello DataCamp!
```

akkor ez jelenik meg:

```
hello DataCamp!
```

Ha viszont így próbálod kiíratni egy változó értékét:

```{shell}
echo USER
```

akkor a változó nevét írja ki, vagyis azt, hogy `USER`.

Ahhoz, hogy a változó értékét kapd meg, egy dollárjelet (`$`) kell elé tenned. Ha ezt írod be:

```{shell}
echo $USER
```

akkor ez jelenik meg:

```
repl
```

Ez mindig így működik: ha egy `X` nevű változó értékét szeretnéd megkapni, `$X` formában kell leírnod. (Így tudja megkülönböztetni a shell, hogy egy „X nevű fájlra" vagy egy „X nevű változó értékére" gondolsz-e.)

`@instructions`
Az `OSTYPE` változó tárolja az általad használt operációs rendszer típusának nevét.
Írasd ki az értékét az `echo` paranccsal.

`@hint`
Hívd meg az `echo` parancsot az `OSTYPE` változóval, elé írva egy `$` jelet.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
echo $OSTYPE
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_correct(
        has_expr_output(strict = True),
        multi(
            has_code('echo', incorrect_msg="Meghívta az `echo` parancsot?"),
            has_code('OSTYPE', incorrect_msg="Kiíratta az `OSTYPE` környezeti változót?"),
            has_code(r'\$OSTYPE', incorrect_msg="Ügyeljen arra, hogy az `OSTYPE` elé egy `$` jelet tegyen.")
        )
    )
)
Ex().success_msg("Kiváló munka a környezeti változók kiíratásával! Remekül kezdte, folytassa így!")
```

---

## Hogyan tárolja még az információkat a shell?

```yaml
type: BulletConsoleExercise
key: e925da48e4
xp: 100
```

A másik fajta változót **shell változónak** nevezzük,
ami olyan, mint egy helyi változó egy programozási nyelvben.

Ahhoz, hogy létrehozz egy shell változót,
egyszerűen csak hozzárendelsz egy értéket egy névhez:

```{shell}
training=seasonal/summer.csv
```

*anélkül*, hogy szóközt tennél az `=` jel elé vagy mögé.
Ha ezzel megvagy,
az alábbi móddal ellenőrizheted a változó értékét:

```{shell}
echo $training
```
```
seasonal/summer.csv
```

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 78f7fd446f
xp: 50
```

`@instructions`
Hozz létre egy `testing` nevű változót `seasonal/winter.csv` értékkel.

`@hint`
*Ne* legyen szóköz a változó neve és az értéke között.

`@solution`
```{shell}
testing=seasonal/winter.csv

```

`@sct`
```{python}
# For some reason, testing the shell variable directly always passes, so we can't do the following.
# Ex().multi(
#     has_cwd('/home/repl'),
#     has_expr_output(
#         expr='echo $testing',
#         output='seasonal/winter.csv',
#         incorrect_msg="Használta a `testing=seasonal/winter.csv` kifejezést a `testing` változó definiálásához?"
#     )
# )
Ex().multi(
    has_cwd('/home/repl'),
    multi(
        has_code('testing', incorrect_msg='Definiált egy `testing` nevű shell változót?'),
        has_code('testing=', incorrect_msg='Közvetlenül a testing után írta be a `=` jelet, szóközök nélkül?'),
        has_code('=seasonal/winter\.csv', incorrect_msg='Beállította a `testing` értékét `seasonal/winter.csv`-re?')
    )
)
```

***

```yaml
type: ConsoleExercise
key: d5e7224f55
xp: 50
```

`@instructions`
Használd a `head -n 1 VALAMI` parancsot, hogy megkapd a `seasonal/winter.csv` első sorát,
de a fájl neve helyett a `testing` változó értékét add meg.

`@hint`
Ne feledd, hogy `$testing` formát kell használnod, nem csak `testing`-et
(a `$` jelre azért van szükség, hogy megkapd a változó értékét).

`@solution`
```{shell}
# We need to re-set the variable for testing purposes for this exercise
# you should only run "head -n 1 $testing"
testing=seasonal/winter.csv
head -n 1 $testing

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_code(r'\$testing', incorrect_msg="Hivatkoztál a shell változóra a `$testing` használatával?"),
    check_correct(
        has_output('^Date,Tooth\s*$'),
        multi(
            has_code('head', incorrect_msg="Meghívtad a `head` parancsot?"),
            has_code('-n', incorrect_msg="Korlátoztad a sorok számát a `-n` használatával?"),
            has_code(r'-n\s+1', incorrect_msg="1 sor megtartása mellett döntöttél a `-n 1` használatával?")     
        )
    )
)
Ex().success_msg("Remek! Nézzük meg, hogyan ismételhetsz meg parancsokat egyszerűen.")
```

---

## Hogyan ismételhetek meg egy parancsot többször?

```yaml
type: ConsoleExercise
key: 920d1887e3
xp: 100
```

A shell változókat **ciklusokban** is használjuk,
amelyekkel parancsokat ismételhetünk meg többször.
Ha lefuttatjuk ezt a parancsot:

```{shell}
for filetype in gif jpg png; do echo $filetype; done
```

az eredménye ez lesz:

```
gif
jpg
png
```

Figyeld meg a ciklus felépítését:

1. A szerkezet: `for` ...változó... `in` ...lista... `; do` ...törzs... `; done`
2. A lista azokat az elemeket tartalmazza, amelyeket a ciklusnak fel kell dolgoznia (esetünkben a `gif`, `jpg` és `png` szavakat).
3. A változó nyomon követi, hogy a ciklus éppen melyik elemet dolgozza fel (esetünkben a `filetype`).
4. A ciklus törzse végzi a tényleges feldolgozást (esetünkben az `echo $filetype`).

Figyeld meg, hogy a törzs a `$filetype` formát használja a változó értékének lekérdezéséhez, nem csak a `filetype`-ot,
épp úgy, mint bármely más shell változó esetében.
Arra is figyelj, hova kerülnek a pontosvesszők:
az első a lista és a `do` kulcsszó közé,
a második pedig a törzs és a `done` kulcsszó közé.

`@instructions`
Módosítsd a ciklust úgy, hogy ezt írja ki:

```
docx
odt
pdf
```

A ciklusváltozó neve `filetype` legyen.

`@hint`
Használd a bevezető szövegben szereplő kódszerkezetet, de a képfájl-típusokat cseréld le dokumentumfájl-típusokra.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
for filetype in docx odt pdf; do echo $filetype; done
```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code('for', incorrect_msg='Meghívta a `for` parancsot?'),
      has_code('filetype', incorrect_msg='Használta a `filetype` nevet ciklusváltozóként?'),
      has_code('in', incorrect_msg='Használta az `in` kulcsszót a fájltípusok listája előtt?'),
      has_code('docx odt pdf', incorrect_msg='Végigment a `docx`, `odt` és `pdf` elemeken ebben a sorrendben?'),
      has_code(r'pdf\s*;', incorrect_msg='Tett pontosvesszőt az utolsó ciklusbeli elem után?'),
      has_code(r';\s*do', incorrect_msg='Használta a `do` kulcsszót az első pontosvessző után?'),
      has_code('echo', incorrect_msg='Meghívta az `echo` parancsot?'),
      has_code(r'\$filetype', incorrect_msg='Kiírta a `$filetype` értékét echo-val?'),
      has_code(r'filetype\s*;', incorrect_msg='Tett pontosvesszőt a ciklus törzse után?'),
      has_code('; done', incorrect_msg='A `done` szóval fejezte be?')
    )
  )
)
Ex().success_msg("Kiváló munka a ciklusokkal! A ciklusok remekül használhatók, ha ugyanazt a dolgot százszor vagy ezerszer el kell végezni.")
```

---

## Hogyan ismételhetek meg egy parancsot minden egyes fájlra?

```yaml
type: ConsoleExercise
key: 8468b70a71
xp: 100
```

A ciklus megírásakor mindig kiírhatod a feldolgozni kívánt fájlok nevét,
de általában jobb megoldás helyettesítő karaktereket (wildcard) használni.
Próbáld ki ezt a ciklust a konzolban:

```{shell}
for filename in seasonal/*.csv; do echo $filename; done
```

Ez a következőt írja ki:

```
seasonal/autumn.csv
seasonal/spring.csv
seasonal/summer.csv
seasonal/winter.csv
```

mivel a shell a `seasonal/*.csv` kifejezést négy fájlnévből álló listává bővíti ki,
mielőtt lefuttatná a ciklust.

`@instructions`
Módosítsd a helyettesítő karakteres kifejezést `people/*`-ra,
hogy a ciklus kiírja a `people` könyvtárban lévő fájlok nevét,
függetlenül attól, hogy van-e kiterjesztésük, és ha igen, milyen.
A ciklusváltozó neveként használd a `filename`-et.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{bash}
for filename in people/*; do echo $filename; done
```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code('for', incorrect_msg='Meghívta a `for` parancsot?'),
      has_code('filename', incorrect_msg='Használta a `filename` kifejezést ciklusváltozóként?'),
      has_code('in', incorrect_msg='Használta az `in` kulcsszót a fájltípusok listája előtt?'),
      has_code('people/\*', incorrect_msg='Megadott egy fájllistát a `people/*` segítségével?'),
      has_code(r'people/\*\s*;', incorrect_msg='Tett pontosvesszőt a fájllista után?'),
      has_code(r';\s*do', incorrect_msg='Használta a `do` kulcsszót az első pontosvessző után?'),
      has_code('echo', incorrect_msg='Meghívta az `echo` parancsot?'),
      has_code(r'\$filename', incorrect_msg='Kiírta az `$filename` értékét az echo paranccsal?'),
      has_code(r'filename\s*;', incorrect_msg='Tett pontosvesszőt a ciklustörzs után?'),
      has_code('; done', incorrect_msg='A `done` kulcsszóval fejezte be?')
    )
  )
)
Ex().success_msg("Hurkolás a javából! A helyettesítő karakterek és a ciklusok erős kombinációt alkotnak.")
```

---

## Hogyan rögzíthetem egy fájlcsoport neveit?

```yaml
type: MultipleChoiceExercise
key: 153ca10317
xp: 50
```

A fájlnevek listájának rögzítéséhez gyakran helyettesítő karakteres kifejezéssel állítanak be egy változót.
Ha például a `datasets` nevű változót így adod meg:

```{shell}
datasets=seasonal/*.csv
```

a fájlok neveit később így jelenítheted meg:

```{shell}
for filename in $datasets; do echo $filename; done
```

Ezzel kevesebbet kell gépelned, és kisebb az esély a hibákra.

<hr>

Ha ezt a két parancsot futtatod a saját mappádban,
hány sornyi kimenetet fognak nyomtatni?

```{shell}
files=seasonal/*.csv
for f in $files; do echo $f; done
```

`@possible_answers`
- Egyet sem: mivel a `files` külön sorban van megadva, a második sorban nincs értéke.
- Egyet: a „files" szót.
- Négyet: mind a négy szezonális adatfájl nevét.

`@hint`
Ne feledd: az `X` önmagában csak annyit jelent, hogy „X", míg a `$X` az `X` nevű változó értékét jelenti.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nem: nem kell ugyanazon a soron definiálnod egy változót, amelyen használod is."
err2 = "Nem: ez a példa ugyanabban a shellben definiálja és használja a `files` változót."
correct3 = "Helyes. A parancs egyenértékű a következővel: `for f in seasonal/*.csv; do echo $f; done`."
Ex().has_chosen(3, [err1, err2, correct3])
```

---

## A változó neve és az értéke közötti különbség

```yaml
type: PureMultipleChoiceExercise
key: 4fcfb63c4f
xp: 50
```

Gyakori hiba, ha elfelejted kitenni a `$` jelet a változó neve elé.
Ha ezt teszed,
a shell a beírt nevet fogja használni
a változó értéke helyett.

Tapasztaltabb felhasználóknál gyakoribb hiba a változó nevének elgépelése.
Ha például így definiálod a `datasets` változót:

```{shell}
datasets=seasonal/*.csv
```

majd ezt írod be:

```{shell}
echo $datsets
```

a shell nem ír ki semmit,
mert a `datsets` (a második „a" nélkül) nincs definiálva.

<hr>

Mi lenne a kimenet, ha ezt a két parancsot a saját könyvtáradban futtatnád?

```{shell}
files=seasonal/*.csv
for f in files; do echo $f; done
```

(A válaszadás előtt figyelmesen olvasd el a ciklus első részét.)

`@hint`
Ne feledd: önmagában az `X` csak annyit jelent, hogy „X", míg a `$X` az `X` nevű változó értékét jelenti.

`@possible_answers`
- [Egy sor: a „files" szó.]
- Négy sor: mind a négy szezonális adatfájl neve.
- Négy üres sor: az `f` változóhoz nem rendelődik érték.

`@feedback`
- Helyes: a ciklus a `files`-t használja a `$files` helyett, így a lista a „files" szóból áll.
- Nem: a ciklus a `files`-t használja a `$files` helyett, így a lista a „files" szóból áll, nem pedig a `files` kifejtéséből.
- Nem: az `f` változót a `for` ciklus automatikusan létrehozza.

---

## Hogyan futtathatok több parancsot egyetlen ciklusban?

```yaml
type: ConsoleExercise
key: 39b5dcf81a
xp: 100
```

A fájlnevek kiíratása hasznos hibakereséshez, de a ciklusok igazi célja, hogy több fájlon is elvégezhess egy adott műveletet.
Ez a ciklus minden adatfájl második sorát írja ki:

```{shell}
for file in seasonal/*.csv; do head -n 2 $file | tail -n 1; done
```

Ugyanolyan felépítésű, mint a korábban már látott ciklusok: az egyetlen különbség, hogy a törzse két parancsból álló pipeline, nem pedig egyetlen parancs.

`@instructions`
Írj egy ciklust, amely minden szezonális fájlban kiírja a 2017 júliusából (`2017-07`) származó utolsó bejegyzést. A ciklus kimenete hasonlítson a következőhöz:

```{shell}
grep 2017-07 seasonal/winter.csv | tail -n 1
```

de **_minden egyes_** szezonális fájlra külön-külön. Használd a `file` nevet a ciklusváltozóhoz, és ne feledd, hogy végig kell menned a `seasonal/*.csv` fájllistán (_a 'seasonal/winter.csv' helyett, mint a példában_).

`@hint`
A ciklus törzse az útmutatóban szereplő grep parancs, amelyben a `seasonal/winter.csv` helyett `$file` szerepel.

`@pre_exercise_code`
```{python}

```

`@solution`
```{bash}
for file in seasonal/*.csv; do grep 2017-07 $file | tail -n 1; done
```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  # Enforce use of for loop, so students can't just use grep -h 2017-07 seasonal/*.csv
  has_code('for', incorrect_msg='Meghívta a `for` parancsot?'),
  check_correct(
    has_expr_output(),
    multi(
      has_code('file', incorrect_msg='A `file` változót használta ciklusváltozóként?'),
      has_code('in', incorrect_msg='Az `in` kulcsszót használta a fájlok listája előtt?'),
      has_code('seasonal/\*', incorrect_msg='Megadta a fájlok listáját a `seasonal/*` segítségével?'),
      has_code(r'seasonal\/\*\.csv\s*;', incorrect_msg='Pontosvesszőt tett a fájlok listája után?'),
      has_code(r';\s*do', incorrect_msg='A `do` kulcsszót használta az első pontosvessző után?'),
      has_code('grep', incorrect_msg='Meghívta a `grep` parancsot?'),
      has_code('2017-07', incorrect_msg='A `2017-07` mintára illesztett?'),
      has_code(r'\$file', incorrect_msg='A `$file` nevet használta a ciklusváltozó neveként?'),
      has_code(r'file\s*|', incorrect_msg='Csővezetéket (pipe) használt a második parancs összekapcsolásához?'),
      has_code(r'tail\s*-n\s*1', incorrect_msg='A `tail -n 1` parancsot használta a második parancsban, hogy kiírja az egyes keresések utolsó találatát?'),
      has_code('; done', incorrect_msg='A `done` kulcsszóval fejezte be?')
    )
  )
)

Ex().success_msg("Hurkonként hurkolva! A helyettesítő karakterek és a ciklusok erőteljes kombinációt alkotnak.")
```

---

## Miért ne használjak szóközt a fájlnevekben?

```yaml
type: PureMultipleChoiceExercise
key: b974b7f45a
xp: 50
```

Grafikus fájlkezelőben kényelmes és praktikus lehet több szóból álló fájlneveket adni, például `July 2017.csv`.
Azonban ez problémát okoz, ha a parancssorban dolgozol.
Tegyük fel például, hogy a `July 2017.csv` fájlt át szeretnéd nevezni `2017 July data.csv` névre.
Ezt nem írhatod be:

```{shell}
mv July 2017.csv 2017 July data.csv
```

mert a shell számára úgy tűnik, mintha négy fájlt – `July`, `2017.csv`, `2017` és (ismét) `July` – próbálnál áthelyezni egy `data.csv` nevű könyvtárba.
Ehelyett idézőjelbe kell tenned a fájlneveket, hogy a shell mindegyiket egyetlen paraméterként kezelje:

```{shell}
mv 'July 2017.csv' '2017 July data.csv'
```

<hr>

Ha van két fájlod, `current.csv` és `last year.csv` (ez utóbbi nevében szóköz van), és beírod a következőt:

```{shell}
rm current.csv last year.csv
```

mi fog történni:

`@hint`
Mit gondolnál, mi történne, ha valaki megmutatná neked ezt a parancsot, és nem tudnád, milyen fájlok léteznek?

`@possible_answers`
- A shell hibaüzenetet ír ki, mert a `last` és a `year.csv` nem létezik.
- A shell törli a `current.csv` fájlt.
- [Mindkettő a fentiek közül.]
- Semmi.

`@feedback`
- Igen, de ez nem minden.
- Igen, de ez nem minden.
- Helyes. A fájlneveket aposztróffal (`'`) vagy idézőjellel (`"`) is körülveheted.
- Sajnos nem.

---

## Hogyan hajthatok végre több műveletet egyetlen ciklusban?

```yaml
type: MultipleChoiceExercise
key: f6d0530991
xp: 50
```

Az eddig látott ciklusok törzsében mindig egyetlen parancs vagy folyamat szerepelt,
de egy ciklus akárhány parancsot tartalmazhat.
Ahhoz, hogy a shell tudja, hol ér véget az egyik és hol kezdődik a következő,
pontosvesszővel kell elválasztanod őket:

```{shell}
for f in seasonal/*.csv; do echo $f; head -n 2 $f | tail -n 1; done
```

```
seasonal/autumn.csv
2017-01-05,canine
seasonal/spring.csv
2017-01-25,wisdom
seasonal/summer.csv
2017-01-11,canine
seasonal/winter.csv
2017-01-03,bicuspid
```

<hr>

Tegyük fel, hogy az előző ciklusban elfelejted a pontosvesszőt az `echo` és a `head` parancs közé tenni,
tehát a shellnek ezt a parancsot adod ki:

```{shell}
for f in seasonal/*.csv; do echo $f head -n 2 $f | tail -n 1; done
```

Mit fog ekkor tenni a shell?

`@possible_answers`
- Hibaüzenetet ír ki.
- Kiír egy-egy sort mind a négy fájlhoz.
- Kiír egy sort az `autumn.csv` fájlhoz (az első fájlhoz).
- Kiírja az egyes fájlok utolsó sorát.

`@hint`
Az `echo` kimenetét át tudod vezetni a `tail`-nek.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nem: a ciklus lefut, csak épp nem csinál semmi értelmeset."
correct2 = "Igen: az `echo` egy olyan sort hoz létre, amely kétszer tartalmazza a fájlnevet, amit a `tail` ezután lemásol."
err3 = "Nem: a ciklus egyszer fut le a négy fájlnév mindegyikére."
err4 = "Nem: a `tail` bemenete az `echo` kimenete minden egyes fájlnévre."
Ex().has_chosen(2, [err1, correct2, err3, err4])
```
