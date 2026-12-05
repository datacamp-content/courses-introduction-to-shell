---
title: Adatok kezelése
description: >-
  Az előző fejezetben megismert parancsokkal a fájlrendszerben mozgathattad a
  dolgokat. Ebben a fejezetben megtanulod, hogyan dolgozz az ezekben a fájlokban
  található adatokkal. A használt eszközök egyszerűek, de szilárd alapot adnak a
  további munkához.
lessons:
  - nb_of_exercises: 12
    title: Hogyan tekinthetem meg egy fájl tartalmát?
---

## Hogyan nézhetem meg egy fájl tartalmát?

```yaml
type: ConsoleExercise
key: 8acc09ede3
xp: 100
```

Mielőtt átnevezel vagy törölsz fájlokat,
érdemes lehet megnézni a tartalmukat.
Ennek legegyszerűbb módja a `cat` parancs,
ami egyszerűen kiírja a fájlok tartalmát a képernyőre.
(A neve a „concatenate" szó rövidítése, ami azt jelenti: „összefűzni",
mivel a parancs egymás után kiírja az összes megadott nevű fájl tartalmát.)

```{shell}
cat agarwal.txt
```
```
name: Agarwal, Jasmine
position: RCT2
start: 2017-04-01
benefits: full
```

`@instructions`
Írasd ki a `course.txt` fájl tartalmát a képernyőre.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{bash}
cat course.txt
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="A parancsod nem a megfelelő kimenetet eredményezte. Használtad a `cat` parancsot a `course.txt` fájl nevével együtt?")
)
Ex().success_msg("Szép munka! Nézzük meg, milyen más módon tekinthetjük meg egy fájl tartalmát.")
```

---

## Hogyan nézhetem meg egy fájl tartalmát darabonként?

```yaml
type: ConsoleExercise
key: d8a30a3f81
xp: 100
```

A `cat` paranccsal kiírathatod nagyobb fájlok tartalmát, majd végiggörgetheted a kimenetet,
de általában kényelmesebb, ha **lapozva** jeleníted meg.
Erre eredetileg a `more` parancs szolgált,
de ezt felváltotta egy fejlettebb parancs, a `less`.
(Az ilyen elnevezés számít humornak a Unix világában.)
Ha a `less` paranccsal nyitsz meg egy fájlt,
egyszerre egy oldal jelenik meg;
a szóköz billentyűvel lapozhatsz tovább, a `q` beírásával pedig kiléphetsz.

Ha a `less` parancsnak több fájl nevét is megadod,
a `:n` (kettőspont és kisbetűs „n") beírásával a következő fájlra léphetsz,
a `:p` paranccsal visszaléphetsz az előzőre,
vagy a `:q` paranccsal kiléphetsz.

Megjegyzés: Ha megnézed a `less` parancsot használó gyakorlatok megoldásait,
a végén egy extra parancsot is látni fogsz, amely *kikapcsolja* a lapozást,
hogy hatékonyan tudjuk tesztelni a megoldásaidat.

`@instructions`
A `less seasonal/spring.csv seasonal/summer.csv` paranccsal nézd meg ezt a két fájlt ebben a sorrendben.
Nyomj szóközt a lapozáshoz, írd be a `:n` parancsot a második fájlra lépéshez, majd a `:q` paranccsal lépj ki.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{bash}
# You can leave out the '| cat' part here:
less seasonal/spring.csv seasonal/summer.csv | cat
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_or(
        has_code(r'\s*less\s+seasonal/spring\.csv\s+seasonal/summer\.csv\s*',
                 incorrect_msg='Használja a `less` parancsot és a fájlneveket. Ne feledje, hogy a `:n` a következő fájlra lépteti.'),
        has_code(r'\s*less\s+seasonal/summer\.csv\s+seasonal/spring\.csv\s*')
    )
)
```

---

## Hogyan nézhetem meg egy fájl elejét?

```yaml
type: MultipleChoiceExercise
key: 82bdc9af65
lang: shell
xp: 50
skills:
  - 1
```

Amikor egy adattudós új adatkészletet kap elemzésre, az első dolga általában az, hogy kiderítse, milyen mezőket tartalmaz, és azoknak milyen értékei vannak.
Ha az adatkészletet egy adatbázisból vagy táblázatkezelőből exportálták,
gyakran **vesszővel elválasztott értékek** (CSV) formátumban tárolják.
Az egyik gyors módja annak, hogy kiderítsd, mit tartalmaz, ha megnézed az első néhány sort.

Ezt a shellben a `head` nevű paranccsal tehetjük meg.
Ahogy a neve is sugallja,
kiírja egy fájl első néhány sorát
(ahol a „néhány" 10 sort jelent),
tehát a következő parancs:

```{shell}
head seasonal/summer.csv
```

a következőt jeleníti meg:

```
Date,Tooth
2017-01-11,canine
2017-01-18,wisdom
2017-01-21,bicuspid
2017-02-02,molar
2017-02-27,wisdom
2017-02-27,wisdom
2017-03-07,bicuspid
2017-03-15,wisdom
2017-03-20,canine
```

<hr>

Mit csinál a `head`, ha a fájlban nincs 10 sor?
(Hogy kiderítsd, nézd meg vele a `people/agarwal.txt` elejét.)

`@possible_answers`
- Hibaüzenetet ír ki, mert a fájl túl rövid.
- Annyi sort jelenít meg, amennyi van.
- Annyi üres sort jelenít meg, hogy összesen 10 legyen.

`@hint`
Mi lenne a leghasznosabb dolog, amit tehetne?

`@pre_exercise_code`
```{python}

```

`@sct`
```{shell}
Ex().has_chosen(2, ["Helytelen: ez nem a leghasznosabb dolog, amit tehetne.",
                    "Helyes!",
                    "Helytelen: ezt lehetetlen lenne megkülönböztetni egy olyan fájltól, amely egy csomó üres sorral ért véget."])
```

---

## Hogyan gépelhetsz kevesebbet?

```yaml
type: BulletConsoleExercise
key: 0b7b8ca8f7
xp: 100
```

A parancssor egyik leghasznosabb eszköze a **tab-kiegészítés**.
Ha elkezded begépelni egy fájl nevét, majd megnyomod a tab billentyűt,
a parancssor megpróbálja automatikusan kiegészíteni az elérési utat.
Ha például beírod, hogy `sea`, és megnyomod a tabot,
kiegészíti a `seasonal/` könyvtárnevet (záró perjellel).
Ha ezután beírod az `a` karaktert, és újra lenyomod a tabot,
kiegészíti az elérési utat `seasonal/autumn.csv`-re.

Ha az elérési út nem egyértelmű,
mint például a `seasonal/s`,
a tab másodszori lenyomása megjeleníti a lehetséges folytatásokat.
Ha beírsz még egy-két karaktert, hogy pontosítsd az elérési utat,
majd újra lenyomod a tabot,
a rendszer kiegészíti a név hátralévő részét.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 4e30296c27
xp: 50
```

`@instructions`
Futtasd a `head seasonal/autumn.csv` parancsot anélkül, hogy begépelnéd a teljes fájlnevet.

`@hint`
Gépeld be az elérési út annyi részét, amennyire szükséged van, majd nyomd meg a tab billentyűt, és ismételd meg a folyamatot.

`@solution`
```{shell}
head seasonal/autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Az ellenőrző nem találta meg a helyes kimenetet a parancsában. Biztos, hogy a `head` parancsot futtatta a `seasonal/autumn.csv` fájlon?")
)
```

***

```yaml
type: ConsoleExercise
key: e249266733
xp: 50
```

`@instructions`
Futtasd a `head seasonal/spring.csv` parancsot anélkül, hogy begépelnéd a teljes fájlnevet.

`@hint`
Gépeld be az elérési út annyi részét, amennyire szükséged van, majd nyomd meg a tab billentyűt, és ismételd meg a folyamatot.

`@solution`
```{shell}
head seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Az ellenőrző nem találta a megfelelő kimenetet a parancsodban. Biztos, hogy a `head` parancsot futtattad a `seasonal/spring.csv` fájlon?")
)
Ex().success_msg("Szép munka! Ha megszokod a tabulátoros kiegészítés használatát, rengeteg időt fogsz vele megtakarítani!")
```

---

## Hogyan szabályozhatom, mit csinálnak a parancsok?

```yaml
type: ConsoleExercise
key: 9eb608f6c9
xp: 100
```

Nem mindig szeretnéd megnézni egy fájl első 10 sorát, ezért a shell lehetővé teszi, hogy megváltoztasd a `head` viselkedését egy **parancssori kapcsoló** (vagy röviden csak „kapcsoló") megadásával.
Ha lefuttatod ezt a parancsot:

```{shell}
head -n 3 seasonal/summer.csv
```

A `head` ekkor csak a fájl első három sorát jeleníti meg.
Ha a `head -n 100` parancsot futtatod,
az első 100 sort jeleníti meg (feltéve, hogy van ennyi),
és így tovább.

Egy kapcsoló neve általában utal a céljára
(például a `-n` a „**n**umber of lines", azaz a sorok számára utal).
A parancsok kapcsolóinak nem feltétlenül kell egy `-` jelből és egyetlen betűből állniuk,
de ez egy széles körben elterjedt konvenció.

Megjegyzés: jó stílusnak számít, ha minden kapcsolót a fájlnevek *elé* teszel,
ezért ezen a tanfolyamon
csak az ilyen válaszokat fogadjuk el.

`@instructions`
Jelenítsd meg a `seasonal` könyvtárban található `winter.csv` fájl első 5 sorát.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
head -n 5 seasonal/winter.csv
```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_correct(
        has_expr_output(incorrect_msg="Biztos vagy benne, hogy a `head` parancsot a `seasonal/winter.csv` fájlon hívod meg?"),
        has_expr_output(strict=True, incorrect_msg="Biztos vagy benne, hogy a `-n 5` jelzőt használtad?")
    ),
    check_not(has_output("2017-02-17,incisor"), incorrect_msg = "Biztos vagy benne, hogy a `-n 5` jelzőt használtad?")
)
Ex().success_msg("Szép munka! Ezzel a technikával elkerülheted, hogy a shelled összeomoljon, ha nagyobb szöveges fájlokat szeretnél megnézni.")
```

---

## Hogyan listázhatok ki mindent egy könyvtár alatt?

```yaml
type: ConsoleExercise
key: f830d46419
xp: 100
```

Ahhoz, hogy egy könyvtár alatt mindent láss,
bármilyen mélyen is legyen beágyazva,
megadhatod az `ls` parancsnak a `-R` kapcsolót
(ez azt jelenti: „rekurzív").
Ha az `ls -R` parancsot futtatod a saját könyvtáradban,
valami ilyesmit fogsz látni:

```
backup          course.txt      people          seasonal

./backup:

./people:
agarwal.txt

./seasonal:
autumn.csv      spring.csv      summer.csv      winter.csv
```

Ez megmutatja az aktuális szint minden fájlját és könyvtárát,
aztán az egyes alkönyvtárak tartalmát,
és így tovább.

`@instructions`
Hogy könnyebben eligazodj abban, mi micsoda,
az `ls` parancsnak van egy másik kapcsolója is, a `-F`, amely minden könyvtár neve után kiír egy `/` jelet,
és minden futtatható program neve után egy `*` jelet.
Futtasd az `ls` parancsot a két kapcsolóval, a `-R` és a `-F` kapcsolóval, valamint a saját könyvtárad teljes elérési útjával,
hogy lásd mindazt, amit tartalmaz.
(A kapcsolók sorrendje nem számít, de a könyvtár nevének a végén kell állnia.)

`@hint`
A saját könyvtáradat megadhatod a `~` jellel, a `.` jellel vagy a teljes elérési útjával.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
ls -R -F /home/repl
```

`@sct`
```{python}
Ex().check_or(
  has_expr_output(incorrect_msg='Használja a `ls -R -F` vagy a `ls -F -R` parancsot a `/home/repl` elérési úttal.'),
  has_expr_output(expr = "ls -R -F .", incorrect_msg='Használja a `ls -R -F` vagy a `ls -F -R` parancsot a `/home/repl` elérési úttal.')
)
Ex().success_msg("Ez egy remek áttekintés, nem igaz?")
```

---

## Hogyan kaphatok segítséget egy paranccsal kapcsolatban?

```yaml
type: BulletConsoleExercise
key: 7b90b8a7cd
xp: 100
```

Régen az emberek a `man` paranccsal (a „manual", azaz kézikönyv rövidítése) tudták meg,
hogy az egyes parancsok mit csinálnak.
Például
a `man head` parancs a következő információt jeleníti meg:

```
HEAD(1)               BSD General Commands Manual              HEAD(1)

NAME
     head -- display first lines of a file

SYNOPSIS
     head [-n count | -c bytes] [file ...]

DESCRIPTION
     This filter displays the first count lines or bytes of each of
     the specified files, or of the standard input if no files are
     specified.  If count is omitted it defaults to 10.

     If more than a single file is specified, each file is preceded by
     a header consisting of the string ``==> XXX <=='' where ``XXX''
     is the name of the file.

SEE ALSO
     tail(1)
```

A `man` automatikusan meghívja a `less` parancsot,
ezért előfordulhat, hogy a szóközzel kell lapoznod az információk között,
a kilépéshez pedig a `:q` parancsot kell használnod.

A `NAME` alatti egysoros leírás röviden elmagyarázza, mit csinál a parancs,
a `SYNOPSIS` alatti összefoglaló pedig felsorolja az összes kapcsolót, amit a parancs ismer.
A szögletes zárójelben `[...]` szereplő részek opcionálisak,
a `|` jel a vagylagos lehetőségeket választja el egymástól,
az ismételhető elemeket pedig `...` jelzi,
így a `head` kézikönyvoldala azt mondja neked, hogy *vagy* a `-n` kapcsolóval adhatsz meg sorok számát,
*vagy* a `-c` kapcsolóval bájtok számát,
és tetszőleges számú fájlnevet megadhatsz neki.

A Unix kézikönyvvel az a baj, hogy tudnod kell, mit keresel.
Ha nem tudod,
kereshetsz a [Stack Overflow-n](https://stackoverflow.com/),
kérdezhetsz a DataCamp Slack-csatornáin,
vagy megnézheted a már ismert parancsok `SEE ALSO` részét.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 52d629048a
xp: 50
```

`@instructions`
Olvasd el a `tail` parancs kézikönyvoldalát, hogy megtudd,
mit csinál, ha a `-n` kapcsolóval megadott szám elé egy `+` jelet teszel.
(Ne feledd, hogy a lapozáshoz a szóközt, a kilépéshez pedig a `q` billentyűt kell használnod.)

`@hint`
Ne feledd: a `man` a „manual" (kézikönyv) rövidítése.

`@solution`
```{shell}
# Run the following command *without* '| cat':
man tail | cat

```

`@sct`
```{python}
Ex().has_code(r'\s*man\s+tail.*', incorrect_msg='Használja a `man` parancsot és a parancs nevét.')
```

***

```yaml
type: ConsoleExercise
key: 6a07958ae0
xp: 50
```

`@instructions`
Használd a `tail` parancsot a `-n +7` kapcsolóval, hogy megjelenítsd a `seasonal/spring.csv` fájl összes sorát, az első hat *kivételével*.

`@hint`
Tegyél egy plusz jelet (+) a megjelenítendő sorok száma elé.

`@solution`
```{shell}
tail -n +7 seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_output('2017-09-07,molar', incorrect_msg="A `tail` parancsot hívja a `seasonal/spring.csv` fájlon?"),
    has_expr_output(strict=True, incorrect_msg="Biztos benne, hogy a `-n +7` kapcsolót használta?")
)
```

---

## Hogyan válassz ki oszlopokat egy fájlból?

```yaml
type: MultipleChoiceExercise
key: 925e9d645a
xp: 50
```

A `head` és a `tail` paranccsal sorokat választhatsz ki egy szöveges fájlból.
Ha oszlopokat szeretnél kiválasztani,
használhatod a `cut` parancsot.
Ennek több kapcsolója is van (ezeket a `man cut` paranccsal nézheted meg),
de a leggyakrabban használt valahogy így néz ki:

```{shell}
cut -f 2-5,8 -d , values.csv
```

Ez azt jelenti:
„válaszd ki a 2–5. és a 8. oszlopot,
vesszőt használva elválasztóként".
A `cut` a `-f` kapcsolót (jelentése: „fields", azaz mezők) használja az oszlopok megadására,
az elválasztó megadására pedig a `-d` kapcsolót (jelentése: „delimiter").
Ezt azért kell megadnod, mert előfordulhat, hogy egyes fájlokban szóköz, tabulátor vagy kettőspont választja el az oszlopokat.

<hr>

Melyik paranccsal választható ki az első oszlop (amely a dátumokat tartalmazza) a `spring.csv` fájlból?

`@possible_answers`
- `cut -d , -f 1 seasonal/spring.csv`
- `cut -d, -f1 seasonal/spring.csv`
- Bármelyik a fentiek közül.
- Egyik sem a fentiek közül, mert a `-f`-nek a `-d` előtt kell állnia.

`@hint`
A kapcsolók sorrendje nem számít.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Igen, de ez nem minden', 'Igen, de ez nem minden', 'Helyes! A szóköz hozzáadása a jelző után jó stílus, de nem kötelező.', 'Nem, a jelzők sorrendje nem számít'])
```

---

## Mire nem képes a `cut`?

```yaml
type: MultipleChoiceExercise
key: b9bb10ae87
xp: 50
```

A `cut` egy meglehetősen egyszerű parancs.
Különösen nem érti az idézőjelek közé tett szövegeket.
Ha például a fájlod így néz ki:

```
Name,Age
"Johel,Ranjit",28
"Sharma,Rupinder",26
```

akkor a:

```{shell}
cut -f 2 -d , everyone.csv
```

a következőt fogja eredményezni:

```
Age
Ranjit"
Rupinder"
```

ahelyett, hogy mindenki életkorát adná vissza,
mert a vezeték- és keresztnév közötti vesszőt oszlopelválasztónak fogja tekinteni.

<hr>

Mi lesz a `cut -d : -f 2-4` kimenete a következő soron:

```
first:second:third:
```

(Figyeld meg a záró kettőspontot.)

`@possible_answers`
- `second`
- `second:third`
- `second:third:`
- Egyik sem a fentiek közül, mert nincs négy mező.

`@hint`
Figyelj a záró kettőspontra.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Nem, van még.', 'Nem, van még.', 'Helyes! A záró kettőspont egy üres negyedik mezőt hoz létre.', 'Nem, a `cut` a legjobbat teszi, amit tud.'])
```

---

## Hogyan ismételhetek meg parancsokat?

```yaml
type: TabConsoleExercise
key: 32c0d30049
xp: 100
```

A shell használatának egyik legnagyobb előnye,
hogy könnyedén megismételhetsz vele korábbi műveleteket.
Ha lefuttattál pár parancsot,
az előre nyíl billentyűvel visszalépkedhetsz közöttük.
A bal és jobb nyilakkal, valamint a delete billentyűvel szerkesztheted is őket.
Az enter lenyomásával pedig lefuttathatod a módosított parancsot.

Ami még jobb: a `history` kiírja a legutóbb futtatott parancsok listáját.
Mindegyik előtt egy sorszám áll, így könnyen újrafuttathatsz egy adott parancsot:
égyszerűen írd be, hogy `!55`, és ez újra lefuttatja az előzményeid 55. parancsát (ha van ennyi parancsod).
Egy parancsot a neve elé írt felkiáltójellel is újrafuttathatsz,
például `!head` vagy `!cut` formában,
ami az adott parancs legutóbbi használatát futtatja le újra.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 188a2fab38
xp: 20
```

`@instructions`
Futtasd le a `head summer.csv` parancsot a saját könyvtáradban (ennek hibát kell adnia).

`@hint`
A tab-kiegészítés nem fog működni, ha nincs hozzá illeszkedő fájlnév.

`@solution`
```{shell}
head summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_code(r'\s*head\s+summer.csv\s*', incorrect_msg="Használja a `head` parancsot és a `summer.csv` fájlnevet. Ne aggódjon, ha hibát jelez. Ennek így kell lennie.")
)
```

***

```yaml
type: ConsoleExercise
key: cba6bf99a5
xp: 20
```

`@instructions`
Válts át a `seasonal` könyvtárba.

`@hint`
Ne feledd, hogy a `cd` a „change directory" (könyvtárváltás) rövidítése.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Ha az aktuális munkakönyvtára (amelyet a `pwd` paranccsal tudhat meg) a `/home/repl`, akkor a `seasonal` mappába a `cd seasonal` paranccsal léphet át.")
)
```

***

```yaml
type: ConsoleExercise
key: 74f5c8d2fc
xp: 20
```

`@instructions`
Futtasd le újra a `head` parancsot a `!head` beírásával.

`@hint`
Ne hagyj szóközt a `!` és az utána következő rész között.

`@solution`
```{shell}
!head

```

`@sct`
```{python}
# !head is expanded into head summer.csv by the terminal, so manually specify expression
# This won't work for the validator though, so we have to use check_or to satisfy it.
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_or(
        has_expr_output(expr = 'head summer.csv',
                        incorrect_msg='Használja a `!head` parancsot a `head` parancs megismétlésére.'),
        has_code('!head')
    )
)
```

***

```yaml
type: ConsoleExercise
key: a28555575a
xp: 20
```

`@instructions`
Nézd meg a `history` paranccsal, hogy mit csináltál eddig.

`@hint`
Figyeld meg, hogy a `history` a legutóbbi parancsokat íja ki utoljára, így azok maradnak a képernyőn a lefutás után.

`@solution`
```{shell}
history

```

`@sct`
```{python}
Ex().has_code(r'history', incorrect_msg='A korábbi parancsok listájának lekéréséhez használja a `history` parancsot jelzők nélkül.')
```

***

```yaml
type: ConsoleExercise
key: 0629b2adf3
xp: 20
```

`@instructions`
Futtasd le újra a `head` parancsot a `!` jel és egy parancsszám beírásával.

`@hint`
Ne hagyj szóközt a `!` és az utána következő rész között.

`@solution`
```{shell}
!3

```

`@sct`
```{python}
# !3 is expanded into head summer.csv by the terminal, so manually specify expression
# This won't work for the validator though, so we have to use check_or to satisfy it.
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_or(
        has_expr_output(expr = 'head summer.csv',
                        incorrect_msg='Használta a `!<a_number>` parancsot az előzmények utolsó `head` parancsának újrafuttatásához?'),
        # The head cmd should appear twice, at positions 1 and 3, though this will change 
        # if the student typed a wrong answer.
        # Since we're also checking output, this should be niche enough to ignore.
        has_code(r'!3'),
        has_code(r'!1') 
    )
)
Ex().success_msg("Szép munka! Lássuk a következőt!")
```

---

## Hogyan válassz ki bizonyos értékeket tartalmazó sorokat?

```yaml
type: BulletConsoleExercise
key: adf1516acf
xp: 100
```

A `head` és a `tail` sorokat választ ki,
a `cut` oszlopokat választ ki,
a `grep` pedig a tartalmuk alapján választ ki sorokat.
A legegyszerűbb formájában
a `grep` egy szövegrészletet kap meg, amelyet egy vagy több fájlnév követ,
és kiírja azoknak a fájloknak a sorait, amelyek tartalmazzák ezt a szöveget.
Például
a `grep bicuspid seasonal/winter.csv`
kiírja a `winter.csv` azon sorait, amelyek tartalmazzák a „bicuspid" szót.

A `grep` mintákra is tud keresni;
ezeket a következő tanfolyamon fogjuk megismerni.
Most fontosabb a `grep` néhány gyakori jelzője:

- `-c`: a találatok számát írja ki a sorok helyett
- `-h`: *nem* írja ki a fájlok nevét több fájlban való keresésnél
- `-i`: figyelmen kívül hagyja a kis- és nagybetűket (pl. a „Regression" és a „regression" is találatnak számít)
- `-l`: a találatokat tartalmazó fájlok nevét írja ki, nem magukat a találatokat
- `-n`: kiírja a találatot tartalmazó sorok sorszámát
- `-v`: megfordítja a keresést, azaz csak azokat a sorokat mutatja, amelyek *nem* felelnek meg a feltételnek

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 0d7ef2baa0
xp: 35
```

`@instructions`
Írd ki a `seasonal/autumn.csv` fájl azon sorainak tartalmát, amelyek tartalmazzák a `molar` szót,
egyetlen paranccsal, a saját mappádban állva. Ne használj jelzőket.

`@hint`
Használd a `grep` parancsot a keresett szóval és a fájl(ok) nevével.

`@solution`
```{shell}
grep molar seasonal/autumn.csv

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("molar", incorrect_msg = "Rákeresett a `molar` kifejezésre?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "Átkereste a `seasonal/autumn.csv` fájlt?")
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: a0eee34d1e
xp: 35
```

`@instructions`
Fordítsd meg a keresést, hogy megtaláld a `seasonal/spring.csv` azon sorait, amelyek *nem* tartalmazzák a `molar` szót, és jelenítsd meg a sorok számát is.
Ne feledd, jó stílusnak számít, ha az összes jelzőt a fájlnevek vagy a keresett szó (jelen esetben a „molar") *elé* teszed.

`@hint`


`@solution`
```{shell}
grep -v -n molar seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("-v", incorrect_msg = "Megfordította a találatot a `-v` kapcsolóval?"),
      has_code("-n", incorrect_msg = "Megjelenítette a sorszámokat a `-n` kapcsolóval?"),
      has_code("molar", incorrect_msg = "Rákeresett a `molar` kifejezésre?"),
      has_code("seasonal/spring.csv", incorrect_msg = "A `seasonal/spring.csv` fájlban keresett?")
    )
  )
)
```

***

```yaml
type: ConsoleExercise
key: f5641234fe
xp: 30
```

`@instructions`
Számold meg, hány sor tartalmazza az `incisor` szót az `autumn.csv` és a `winter.csv` fájlokban összesen.
(Ezt is egyetlen paranccsal futtasd, a saját mappádban állva.)

`@hint`
Ne feledd, a sorok megszámolásához a `-c` jelzőt kell használnod a `grep`-pel.

`@solution`
```{shell}
grep -c incisor seasonal/autumn.csv seasonal/winter.csv

```

`@sct`
```{python}
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    has_expr_output(),
    multi(
      has_code("grep", incorrect_msg = "Meghívta a `grep` parancsot?"),
      has_code("-c", incorrect_msg = "Lekérte a számokat a `-c` kapcsolóval?"),
      has_code("incisor", incorrect_msg = "Rákeresett az `incisor` kifejezésre?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "Átkereste a `seasonal/autumn.csv` fájlt?"),
      has_code("seasonal/winter.csv", incorrect_msg = "Átkereste a `seasonal/winter.csv` fájlt?")
    )
  )
)
```

---

## Miért nem mindig biztonságos szövegként kezelni az adatokat?

```yaml
type: MultipleChoiceExercise
key: 11914639fc
xp: 50
```

A `cut` kézikönyvoldalának `SEE ALSO` szakasza egy `paste` nevű parancsra hivatkozik,
amellyel az adatfájlokat össze lehet fűzni, nem csak feldarabolni.

<hr>

Olvasd el a `paste` kézikönyvoldalát,
majd futtasd le a `paste` parancsot, hogy vesszőt elválasztóként használva egyetlen táblázatba fűzd össze az őszi és téli adatfájlokat.
Mi a probléma az eredménnyel adatelemzési szempontból?

`@possible_answers`
- Az oszlopfejlécek ismétlődnek.
- Az utolsó néhány sorban nem megfelelő számú oszlop van.
- A `winter.csv` fájl néhány adata hiányzik.

`@hint`
Ha vesszőt használva elválasztóként `cut`-tal dolgoznád fel a `paste` kimenetét,
helyes választ kapnál?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = 'Igaz, de ez nem feltétlenül hiba.'
correct2 = 'Helyes: a sorok oszlopokkal való összefűzése csak egy üres oszlopot hoz létre az elején, nem kettőt.'
err3 = 'Nem, az összes téli adat megtalálható.'
Ex().has_chosen(2, [err1, correct2, err3])
```
