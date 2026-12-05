---
title: Fájlok és könyvtárak kezelése
description: >-
  Ez a fejezet rövid bevezetést nyújt az Unix shellbe. Megtudhatod, miért
  használják még mindig közel 50 év után is, hogyan viszonyul a talán számodra
  ismerősebb grafikus eszközökhöz, hogyan mozoghatsz benne, és hogyan hozhatsz
  létre, módosíthatsz és törölhetsz fájlokat és mappákat.
free_preview: true
lessons:
  - nb_of_exercises: 12
    title: Hogyan viszonyul a shell az asztali felülethez?
---

## Miben különbözik a shell az asztali felülettől?

```yaml
type: PureMultipleChoiceExercise
key: badd717ea4
xp: 50
```

Egy olyan operációs rendszer, mint a Windows, a Linux vagy a Mac OS, egy speciális program.
A számítógép processzorát, merevlemezét és hálózati kapcsolatát vezérli,
de a legfontosabb feladata az, hogy más programokat futtasson.

Mivel az emberek nem digitálisak,
szükségük van egy felületre, amellyel kapcsolatba léphetnek az operációs rendszerrel.
Manapság a legelterjedtebb ilyen felület a grafikus fájlkezelő,
amely a kattintásokat és dupla kattintásokat fájlok megnyitására és programok futtatására vonatkozó parancsokká alakítja.
Mielőtt a számítógépeknek grafikus kijelzőjük lett volna,
az emberek egy **parancssori shell** nevű programba gépelték be az utasításaikat.
Minden egyes parancs megadásakor
a shell lefuttat néhány másik programot,
emberi szem számára olvasható formában kiírja az eredményüket,
majd megjelenít egy *promptot*, jelezve, hogy készen áll a következő parancs fogadására.
(A neve onnan ered, hogy ez a számítógép „külső héjának" [angolul: shell] tekinthető.)

Elsőre talán esetlennek tűnhet begépelni a parancsokat kattintás és húzás helyett,
de ahogy látni fogod,
ha egyszer elkezded pontosan megfogalmazni, mit szeretnél, hogy a számítógép tegyen,
a régi parancsokat új parancsokká kombinálhatod,
és néhány billentyűleütéssel automatizálhatod az ismétlődő műveleteket.

<hr>
Milyen kapcsolat van a legtöbbek által használt grafikus fájlkezelő és a parancssori shell között?

`@hint`
Ne feledd, hogy a felhasználó csak egy programon keresztül léphet kapcsolatba az operációs rendszerrel!

`@possible_answers`
- A fájlkezelővel fájlokat tekinthetsz meg és szerkeszthetsz, a shell pedig programok futtatására szolgál.
- A fájlkezelő a shellre épül.
- A shell az operációs rendszer része, míg a fájlkezelő különálló program.
- [Mindkettő felület az operációs rendszernek szóló parancsok kiadására.]

`@feedback`
- Mindkettő lehetővé teszi, hogy fájlokat tekints meg és szerkessz, illetve programokat futtass.
- A grafikus fájlkezelők és a shell egyaránt ugyanazokat az operációs rendszer szintű függvényeket hívják meg a háttérben.
- A shell és a fájlkezelő is olyan programok, amelyek a felhasználói parancsokat (begépelve vagy kattintással megadva) az operációs rendszernek szóló hívásokká alakítják.
- Helyes! Mindkettő fogadja a felhasználó parancsait (akár begépelve, akár kattintással adta meg őket), és továbbítja azokat az operációs rendszernek.

---

## Hol vagyok?

```yaml
type: MultipleChoiceExercise
key: 7c1481dbd3
xp: 50
```

A **fájlrendszer** kezeli a fájlokat és könyvtárakat (vagyis mappákat).
Mindegyiket egy **abszolút elérési út** azonosítja,
ami megmutatja, hogyan jutsz el oda a fájlrendszer **gyökérkönyvtárából**:
a `/home/repl` a `home` könyvtáron belüli `repl` könyvtárat jelöli,
a `/home/repl/course.txt` pedig egy `course.txt` nevű fájlt ebben a könyvtárban,
míg az önmagában álló `/` a gyökérkönyvtárat jelenti.

Ha meg szeretnéd tudni, hol tartózkodsz a fájlrendszerben,
futtasd a `pwd` parancsot
(a „**p**rint **w**orking **d**irectory" rövidítése).
Ez kiírja az aktuális munkakönyvtárad abszolút elérési útját,
vagyis azt a helyet, ahol a shell alapértelmezetten futtatja a parancsokat, és keresi a fájlokat.

<hr>
Futtasd a `pwd` parancsot!
Hol tartózkodsz most?

`@possible_answers`
- `/home`
- `/repl`
- `/home/repl`

`@hint`
A Unix-rendszerek jellemzően a felhasználók saját könyvtárait a `/home` alá helyezik.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "Ez nem a helyes elérési út."
correct = "Helyes - Ön a `/home/repl` könyvtárban van."

Ex().has_chosen(3, [err, err, correct])
```

---

## Hogyan tudom azonosítani a fájlokat és könyvtárakat?

```yaml
type: MultipleChoiceExercise
key: f5b0499835
xp: 50
```

A `pwd` megmutatja, hol vagy éppen.
Ahhoz, hogy megtudd, mi van ott,
írd be az `ls` parancsot (ami a „**l**i**s**ting", azaz listázás rövidítése), majd nyomd meg az entert.
Önmagában
az `ls` kilistázza az aktuális könyvtárad tartalmát
(amelyet a `pwd` mutat).
Ha hozzáadsz néhány fájlnevet,
az `ls` kilistázza őket,
ha pedig könyvtárneveket adsz hozzá,
akkor azok tartalmát listázza ki.
Például
az `ls /home/repl` megmutatja, mi van a kiinduló könyvtáradban
(amelyet általában **saját könyvtárnak** hívnak).

<hr>
Használd az `ls` parancsot a megfelelő argumentummal, hogy kilistázd a `/home/repl/seasonal` könyvtár fájljait
(amely a fogászati műtétek adatait tartalmazza dátum szerint, évszakokra bontva).
Melyik fájl *nincs* ebben a könyvtárban?

`@possible_answers`
- `autumn.csv`
- `fall.csv`
- `spring.csv`
- `winter.csv`

`@hint`
Ha megadsz egy elérési utat az `ls` parancsnak, megmutatja, mi van abban az elérési útban.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "Az a fájl a `seasonal` könyvtárban található."
correct = "Helyes - az a fájl *nem* a `seasonal` könyvtárban található."

Ex().has_chosen(2, [err, correct, err, err])
```

---

## Hogyan azonosíthatok még fájlokat és könyvtárakat?

```yaml
type: BulletConsoleExercise
key: a766184b59
xp: 100
```

Az abszolút elérési út olyan, mint egy szélességi és hosszúsági koordináta: mindig ugyanazt jelenti, bárhol is vagy éppen. A **relatív elérési út** ezzel szemben onnan indulva ad meg egy helyet, ahol éppen vagy: olyan, mintha azt mondanád, hogy „20 kilométerre északra".

Példák:
- Ha a `/home/repl` könyvtárban vagy, akkor a `seasonal` **relatív** elérési út ugyanazt a könyvtárat jelöli, mint a `/home/repl/seasonal` **abszolút** elérési út.
- Ha a `/home/repl/seasonal` könyvtárban vagy, akkor a `winter.csv` **relatív** elérési út ugyanazt a fájlt jelöli, mint a `/home/repl/seasonal/winter.csv` **abszolút** elérési út.

A shell az elérési út első karaktere alapján dönti el, hogy az adott útvonal abszolút vagy relatív: ha `/`-rel kezdődik, akkor abszolút. Ha *nem* `/`-rel kezdődik, akkor relatív.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 9db1ed7afd
xp: 35
```

`@instructions`
A `/home/repl` könyvtárban vagy. Használd az `ls` parancsot egy **relatív elérési úttal**, hogy kilistázd azt a fájlt, amelynek abszolút elérési útja `/home/repl/course.txt` (és csak ezt a fájlt).

`@hint`
A jelenlegi helyed alatt lévő fájlhoz vagy könyvtárhoz gyakran úgy tudod megadni a relatív elérési utat,
hogy a jelenlegi helyed abszolút elérési útját
levonod a keresett elem abszolút elérési útjából.

`@solution`
```{shell}
ls course.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nem hívta meg az `ls` parancsot a fájllista előállításához."), # to prevent `echo "course.txt"`
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +course.txt", incorrect_msg = "A parancsa nem a megfelelő fájllistát állította elő. Használja az `ls` parancsot, utána a `/home/repl/course.txt` relatív elérési útjával.")
    )
)
```

***

```yaml
type: ConsoleExercise
key: 4165425bf6
xp: 35
```

`@instructions`
A `/home/repl` könyvtárban vagy.
Használd az `ls` parancsot egy **relatív** elérési úttal,
hogy kilistázd a `/home/repl/seasonal/summer.csv` fájlt (és csak ezt a fájlt).

`@hint`
A relatív elérési utak *nem* kezdődnek perjellel ('/').

`@solution`
```{shell}
ls seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nem az `ls` paranccsal hívta meg a fájllista létrehozását."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +seasonal/summer.csv", incorrect_msg = "A parancsa nem a megfelelő fájllistát hozta létre. Használja az `ls` parancsot, majd a `/home/repl/seasonal/summer.csv` relatív elérési útját.")
    )
)
```

***

```yaml
type: ConsoleExercise
key: b5e66d3741
xp: 30
```

`@instructions`
A `/home/repl` könyvtárban vagy.
Használd az `ls` parancsot egy **relatív** elérési úttal,
hogy kilistázd a `/home/repl/people` könyvtár tartalmát.

`@hint`
A relatív elérési utak nem kezdődnek perjellel ('/').

`@solution`
```{shell}
ls people

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nem hívta meg az `ls` parancsot a fájllista generálásához."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +people", incorrect_msg = "A parancsa nem generálta a megfelelő fájllistát. Használja az `ls` parancsot egy relatív útvonallal a `/home/repl/people` könyvtárhoz.")
    )
)
Ex().success_msg("Szép munka! Most, hogy már tudja, hogyan lehet fájlokat és könyvtárakat listázni, nézzük meg, hogyan lehet mozogni a fájlrendszerben!")
```

---

## Hogyan léphetek át egy másik könyvtárba?

```yaml
type: BulletConsoleExercise
key: dbdaec5610
xp: 100
```

Ahogyan egy fájlböngészőben a mappákra duplán kattintva lehet mozogni,
úgy a fájlrendszerben is lehet mozogni a `cd` paranccsal
(ami a „change directory", azaz „könyvtárváltás" rövidítése).

Ha beírod, hogy `cd seasonal`, majd kiadod a `pwd` parancsot,
a parancssor azt mutatja, hogy most a `/home/repl/seasonal` könyvtárban vagy.
Ha ezután önmagában futtatod az `ls` parancsot,
megjeleníti a `/home/repl/seasonal` tartalmát,
hiszen éppen ott vagy.
Ha vissza szeretnél térni a saját könyvtáradba, a `/home/repl` helyre,
használhatod a `cd /home/repl` parancsot.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 3d0bfdd77d
xp: 35
```

`@instructions`
Jelenleg a `/home/repl`/ könyvtárban vagy.
Válts át a `/home/repl/seasonal` könyvtárba relatív elérési út használatával.

`@hint`
Ne feledd, hogy a `cd` a „change directory" (könyvtárváltás) rövidítése, és hogy a relatív elérési utak nem kezdődnek perjellel ('/').

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Ha az aktuális munkakönyvtára (amit a `pwd` paranccsal tudhat meg) a `/home/repl`, akkor a `cd seasonal` paranccsal léphet a `seasonal` mappába.")
)
```

***

```yaml
type: ConsoleExercise
key: e69c8eac15
xp: 35
```

`@instructions`
A `pwd` paranccsal ellenőrizd, hogy valóban ott vagy-e.

`@hint`
Ne feledd, hogy a parancs begépelése után nyomd meg az „Enter" vagy „Return" billentyűt.

`@solution`
```{shell}
pwd

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_correct(
      has_expr_output(),
      has_code('pwd')
    )
)
```

***

```yaml
type: ConsoleExercise
key: f6b265bd7f
xp: 30
```

`@instructions`
Használd az `ls` parancsot elérési út nélkül, hogy megnézd, mi van abban a könyvtárban.

`@hint`
Ne feledd, hogy a parancs után nyomd meg az „Enter" vagy „Return" billentyűt.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_correct(
      has_expr_output(),
      has_code('ls', incorrect_msg="A parancsa nem a megfelelő kimenetet generálta. Használta a `ls` parancsot elérési út nélkül, hogy megjelenítse az aktuális könyvtár tartalmát?")
    )
)

Ex().success_msg("Szép munka! Ez az almappákba való lenavigálásról szólt. Mi a helyzet a felfelé lépkedéssel? Nézzük meg!")
```

---

## Hogyan léphetek feljebb egy könyvtárral?

```yaml
type: PureMultipleChoiceExercise
key: 09c717ef76
xp: 50
```

Egy könyvtár **szülője** az a könyvtár, amely fölötte helyezkedik el.
Például a `/home` a `/home/repl` szülője,
a `/home/repl` pedig a `/home/repl/seasonal` szülője.
A szülőkönyvtár abszolút útvonalát mindig megadhatod az olyan parancsoknak, mint a `cd` és az `ls`.
Gyakrabban azonban
azt a tényt fogod kihasználni,
hogy a `..`
speciális útvonal (két pont, szóköz nélkül) azt jelenti: „az aktuális könyvtár feletti könyvtár".
Ha a `/home/repl/seasonal` könyvtárban vagy,
az `cd ..` feljebb visz a `/home/repl` könyvtárba.
Ha még egyszer kiadod az `cd ..` parancsot,
az a `/home` könyvtárba visz.
Egy újabb `cd ..` a *gyökérkönyvtárba* (`/`) visz,
ami a fájlrendszer legteteje.
(Ne feledd, hogy szóköz van a `cd` és a `..` között - ez egy parancs és egy útvonal, nem pedig egyetlen négybetűs parancs.)

Egy önmagában álló pont, azaz `.`, mindig az „aktuális könyvtárat" jelenti,
így az önmagában álló `ls` és az `ls .` ugyanazt csinálja,
míg a `cd .` nem fejt ki hatást
(mivel abba a könyvtárba visz, amelyben épp vagy).

Az utolsó speciális útvonal a `~` (tilde karakter),
ami a „saját könyvtáradat" jelenti,
például a `/home/repl` könyvtárat.
Bárhol is vagy,
az `ls ~` mindig a saját könyvtárad tartalmát listázza,
a `cd ~` pedig mindig hazavisz.

<hr>
Ha a `/home/repl/seasonal` könyvtárban vagy,
hova visz az `cd ~/../.` parancs?

`@hint`
Kövesd végig az útvonalat könyvtáranként.

`@possible_answers`
- `/home/repl`
- [`/home`]
- `/home/repl/seasonal`
- `/` (a gyökérkönyvtár)

`@feedback`
- Nem, de a `~` vagy a `..` önmagában odavinne.
- Helyes! Az útvonal jelentése: „saját könyvtár", „egy szinttel feljebb", „itt".
- Nem, de a `.` önmagában ezt tenné.
- Nem, az útvonal utolsó része `.` (jelentése: „itt"), nem pedig `..` (jelentése: „feljebb").

---

## Hogyan másolhatok fájlokat?

```yaml
type: BulletConsoleExercise
key: 832de9e74c
xp: 100
```

Gyakran lesz szükséged arra, hogy fájlokat másolj,
más könyvtárakba helyezz át a rendszerezés érdekében,
vagy átnevezz őket.
Ez a `cp` paranccsal tehető meg, ami a "copy" (másolás) rövidítése.
Ha az `original.txt` egy létező fájl,
akkor a következő:

```{shell}
cp original.txt duplicate.txt
```

létrehoz egy másolatot `original.txt` fájlról `duplicate.txt` néven.
Ha már létezett egy `duplicate.txt` nevű fájl,
az felülíródik.
Ha a `cp` utolsó paramétere egy létező könyvtár,
akkor egy ilyen parancs:

```{shell}
cp seasonal/autumn.csv seasonal/winter.csv backup
```

*az összes* fájlt abba a könyvtárba másolja.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 6ab3fb1e25
xp: 50
```

`@instructions`
Készíts egy másolatot a `seasonal/summer.csv` fájlról a `backup` könyvtárban (ami szintén a `/home/repl` alatt van),
és nevezd el az új fájlt `summer.bck`-nek.

`@hint`
Kombináld a célkönyvtár nevét és a másolt fájl nevét,
hogy létrehozd az új fájl relatív elérési útját.

`@solution`
```{shell}
cp seasonal/summer.csv backup/summer.bck

```

`@sct`
```{python}
Ex().check_correct(
    check_file('/home/repl/backup/summer.bck', missing_msg="Úgy tűnik, a `summer.bck` nem létezik a `backup` könyvtárban. Adjon meg két elérési utat a `cp` parancsnak: a meglévő fájlt (`seasonal/summer.csv`) és a célfájlt (`backup/summer.bck`)."),
    has_cwd('/home/repl')
)
```

***

```yaml
type: ConsoleExercise
key: d9e1214bb0
xp: 50
```

`@instructions`
Másold át a `spring.csv` és a `summer.csv` fájlokat a `seasonal` könyvtárból a `backup` könyvtárba,
*anélkül*, hogy megváltoztatnád az aktuális munkakönyvtáradat (`/home/repl`).

`@hint`
Használd a `cp` parancsot a másolni kívánt fájlok neveivel,
*majd utánuk* add meg a célkönyvtár nevét.

`@solution`
```{shell}
cp seasonal/spring.csv seasonal/summer.csv backup

```

`@sct`
```{python}
patt = "Úgy tűnik, hogy a(z) `%s` nem lett átmásolva a `backup` könyvtárba. Adjon meg két fájlnevet és egy könyvtárnevet a `cp` parancsnak."
Ex().multi(
    has_cwd('/home/repl', incorrect_msg="Ügyeljen arra, hogy a fájlokat a(z) `{{dir}}` könyvtárban másolja! Használja a `cd {{dir}}` parancsot, hogy visszanavigáljon oda."),
    check_file('/home/repl/backup/spring.csv', missing_msg=patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=patt%'summer.csv')
)
Ex().success_msg("Szép munka! A másoláson kívül azt is tudnunk kell, hogyan lehet fájlokat áthelyezni egyik könyvtárból a másikba. Ezt a következő gyakorlatban tanulja meg!")
```

---

## Hogyan helyezhetek át egy fájlt?

```yaml
type: ConsoleExercise
key: 663a083a3c
xp: 100
```

Míg a `cp` másolja a fájlt, a `mv` áthelyezi az egyik könyvtárból a másikba, mintha csak egy grafikus fájlkezelőben húztad volna át.
A paramétereit ugyanúgy kezeli, mint a `cp`,
így a következő parancs:

```{shell}
mv autumn.csv winter.csv ..
```

áthelyezi az `autumn.csv` és a `winter.csv` fájlokat az aktuális munkakönyvtárból
egy szinttel feljebb, a szülőkönyvtárba
(mivel a `..` mindig az aktuális helyed feletti könyvtárra utal).

`@instructions`
A `/home/repl` könyvtárban vagy, amelynek alkönyvtárai a `seasonal` és a `backup`.
Egyetlen paranccsal helyezd át a `spring.csv` és a `summer.csv` fájlokat a `seasonal` könyvtárból a `backup` könyvtárba.

`@hint`


`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
mv seasonal/spring.csv seasonal/summer.csv backup
```

`@sct`
```{python}
backup_patt="A(z) `%s` fájl nem található a `backup` könyvtárban. Megfelelően használta a `mv` parancsot? Két fájlnevet és egy könyvtárat kell paraméterként megadni a `mv` parancsnak."
seasonal_patt="A(z) `%s` fájl még mindig a `seasonal` könyvtárban van. Ügyeljen arra, hogy a fájlokat a `mv` paranccsal mozgassa, ne a `cp` paranccsal másolja!"
Ex().multi(
    check_file('/home/repl/backup/spring.csv', missing_msg=backup_patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=backup_patt%'summer.csv'),
    check_not(check_file('/home/repl/seasonal/spring.csv'), incorrect_msg=seasonal_patt%'spring.csv'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg=seasonal_patt%'summer.csv')
)
Ex().success_msg("Szép munka, folytassuk ezt a parancssoros vonatozást!")
```

---

## Hogyan nevezhetem át a fájlokat?

```yaml
type: BulletConsoleExercise
key: 001801a652
xp: 100
```

A `mv` paranccsal fájlokat is átnevezhetsz. Ha lefuttatod a következőt:

```{shell}
mv course.txt old-course.txt
```

akkor a jelenlegi munkakönyvtárban lévő `course.txt` fájl „átkerül" az `old-course.txt` fájlba.
Ez eltér attól, ahogyan a fájlkezelők működnek,
de gyakran jól jön.

Egy figyelmeztetés:
a `cp`-hez hasonlóan
a `mv` is felülírja a meglévő fájlokat.
Ha
például
már van egy `old-course.txt` nevű fájlod,
akkor a fenti parancs lecseréli azt a `course.txt` tartalmára.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 710187c8c7
xp: 35
```

`@instructions`
Lépj be a `seasonal` könyvtárba.

`@hint`
Ne feledd, hogy a `cd` a „change directory" (könyvtárváltás) rövidítése, és hogy a relatív elérési utak nem kezdődnek „/" jellel.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Ha az aktuális munkakönyvtára (amelyet a `pwd` paranccsal tudhat meg) a `/home/repl`, akkor a `cd seasonal` paranccsal léphet a `seasonal` mappába.")
)
```

***

```yaml
type: ConsoleExercise
key: ed5fe1df23
xp: 35
```

`@instructions`
Nevezd át a `winter.csv` fájlt `winter.csv.bck` névre.

`@hint`
Használd a `mv` parancsot, megadva előbb a fájl jelenlegi nevét, majd azt a nevet, amit szeretnél neki adni.

`@solution`
```{shell}
mv winter.csv winter.csv.bck

```

`@sct`
```{python}
hint = " Használd a `mv` parancsot két argumentummal: az átnevezni kívánt fájllal (`winter.csv`) és a fájl új nevével (`winter.csv.bck`)."
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    multi(
        check_file('/home/repl/seasonal/winter.csv.bck', missing_msg="Arra számítottunk, hogy a `winter.csv.bck` fájlt megtaláljuk a könyvtárban." + hint),
        check_not(check_file('/home/repl/seasonal/winter.csv'), incorrect_msg="Már nem számítottunk arra, hogy a `winter.csv` fájl a könyvtárban lesz." + hint)
    )
)
```

***

```yaml
type: ConsoleExercise
key: 1deee4c768
xp: 30
```

`@instructions`
Futtasd le az `ls` parancsot, hogy ellenőrizd, minden sikerült-e.

`@hint`
Ne feledd megnyomni az „Enter" vagy „Return" billentyűt a parancs futtatásához.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    has_expr_output(incorrect_msg="Használta már az `ls` parancsot az aktuális munkakönyvtár tartalmának listázásához?")
)
Ex().multi(
    has_cwd("/home/repl/seasonal"),
    check_correct(
      has_expr_output(strict=True),
      has_code("ls", incorrect_msg = "A parancsa nem a megfelelő fájllistát hozta létre. Használja az `ls` parancsot argumentumok nélkül az aktuális munkakönyvtár tartalmának listázásához.")
    )
)
Ex().success_msg("Másolás, áthelyezés, átnevezés — mindezt tökéletesen érti! Következő lépés: fájlok törlése.")
```

---

## Hogyan törölhetek fájlokat?

```yaml
type: BulletConsoleExercise
key: '2734680614'
xp: 100
```

Fájlokat másolni és mozgatni is tudunk;
a törlésükhöz
az `rm` parancsot használjuk,
ami a „remove" (eltávolítás) szóból ered.
Ahogy a `cp` és `mv` esetében,
itt is megadhatod az `rm` parancsnak annyi fájl nevét, amennyit csak szeretnél, például:

```{shell}
rm thesis.txt backup/thesis-2017-08.txt
```

ez eltávolítja mind a `thesis.txt`, mind a `backup/thesis-2017-08.txt` fájlt

Az `rm` pontosan azt teszi, amit a neve is mond,
méghozzá azonnal:
a grafikus fájlkezelőkkel ellentétben
a shellben nincs lomtár,
szóval ha beírod a fenti parancsot,
a szakdolgozatod örökre elveszik.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: d7580f7bd4
xp: 25
```

`@instructions`
A `/home/repl` könyvtárban vagy.
Lépj be a `seasonal` könyvtárba.

`@hint`
Ne feledd, hogy a `cd` a „change directory" (könyvtárváltás) kifejezésből ered, és hogy a relatív elérési út nem kezdődik kezdő „/" jellel.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().has_cwd('/home/repl/seasonal')
```

***

```yaml
type: ConsoleExercise
key: 1c21cc7039
xp: 25
```

`@instructions`
Töröld az `autumn.csv` fájlt.

`@hint`
Ne feledd, hogy az `rm` a „remove" (eltávolítás) szóból ered.

`@solution`
```{shell}
rm autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_not(check_file('/home/repl/seasonal/autumn.csv'), incorrect_msg="Nem számítottunk arra, hogy az `autumn.csv` fájl még mindig a `seasonal` könyvtárban van. Használja az `rm` parancsot a törölni kívánt fájl elérési útjával."),
    has_code('rm', incorrect_msg = 'A fájl eltávolításához használja az `rm` parancsot, ne pedig az áthelyezést.')
)
```

***

```yaml
type: ConsoleExercise
key: 09f2d105cd
xp: 25
```

`@instructions`
Térj vissza a saját könyvtáradba.

`@hint`
Ha elérési út megadása nélkül használod a `cd` parancsot, az a saját könyvtáradba visz.

`@solution`
```{shell}
cd

```

`@sct`
```{python}
Ex().has_cwd('/home/repl', incorrect_msg="Használja a `cd ..` vagy a `cd ~` parancsot a saját könyvtárba való visszatéréshez.")
```

***

```yaml
type: ConsoleExercise
key: 9eaf49744c
xp: 25
```

`@instructions`
Töröld a `seasonal/summer.csv` fájlt anélkül, hogy újra könyvtárat váltanál.

`@hint`
Ne feledd, hogy az `rm` a „remove" (eltávolítás) szóból ered.

`@solution`
```{shell}
rm seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg="Nem számítottunk arra, hogy a `summer.csv` még mindig a `seasonal` könyvtárban legyen. Használja az `rm` parancsot az eltávolítani kívánt fájl elérési útjával."),
    has_code('rm', incorrect_msg = 'Használja az `rm` parancsot a fájl eltávolításához, ne pedig az áthelyezéséhez.')
)
Ex().success_msg("Lenyűgöző! Irány a következő feladat!")
```

---

## Hogyan hozhatok létre és törölhetek könyvtárakat?

```yaml
type: BulletConsoleExercise
key: 63e8fbd0c2
xp: 100
```

A `mv` parancs a könyvtárakat ugyanúgy kezeli, mint a fájlokat:
ha a saját főkönyvtáradban vagy, és lefuttatod az `mv seasonal by-season` parancsot,
például
a `mv` átnevezi a `seasonal` könyvtárat `by-season` névre.
Az `rm` parancs azonban
másképp működik.

Ha megpróbálsz egy könyvtárat törölni az `rm` paranccsal,
a shell hibaüzenetet ír ki, amely szerint ezt nem teheti meg,
elsősorban azért, hogy megakadályozza, hogy véletlenül törölj egy egész, munkával teli könyvtárat.
Ehelyett
használhatod a `rmdir` nevű külön parancsot.
A nagyobb biztonság érdekében
ez csak akkor működik, ha a könyvtár üres,
tehát a könyvtárban lévő fájlokat *előbb* törölnöd kell, csak utána a könyvtárat magát.
(A tapasztaltabb felhasználók ugyanezt elérhetik az `rm` parancs `-r` kapcsolójával is;
a parancsok kapcsolóiról a következő fejezetben lesz szó.)

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 5a81bb8589
xp: 25
```

`@instructions`
Anélkül, hogy könyvtárat váltanál,
töröld az `agarwal.txt` fájlt a `people` könyvtárból.

`@hint`
Ne feledd, hogy az `rm` az angol „remove" (törlés) szóból ered, és hogy a relatív elérési út nem kezdődik „/" jellel.

`@solution`
```{shell}
rm people/agarwal.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/people/agarwal.txt'), incorrect_msg="A(z) `agarwal.txt` fájlnak már nem szabad a `/home/repl/people` mappában lennie. Helyesen használta az `rm` parancsot?"),
    has_expr_output(expr = 'ls people', output = '', incorrect_msg = 'Még mindig vannak fájlok a `people` mappában. Ha egyszerűen csak áthelyezte a(z) `agarwal.txt` fájlt, vagy új fájlokat hozott létre, törölje mindet.')
)
```

***

```yaml
type: ConsoleExercise
key: 661633e531
xp: 25
```

`@instructions`
Mivel a `people` könyvtár most már üres,
egyetlen paranccsal töröld azt.

`@hint`
Ne feledd, hogy az `rm` csak fájlokon működik.

`@solution`
```{shell}
rmdir people

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(has_dir('/home/repl/people'),
              incorrect_msg = "A(z) 'people' könyvtárnak már nem szabad a saját könyvtárában lennie. Használja a `rmdir` parancsot az eltávolításához!")
)
```

***

```yaml
type: ConsoleExercise
key: 89f7ffc1da
xp: 25
```

`@instructions`
Mivel egy könyvtár nem fájl,
használnod kell az `mkdir directory_name` parancsot
ahhoz, hogy új (üres) könyvtárat hozz létre.
Ezzel a paranccsal hozz létre egy `yearly` nevű új könyvtárat a saját főkönyvtáradban.

`@hint`
Futtasd az `mkdir` parancsot a létrehozni kívánt könyvtár nevével.

`@solution`
```{shell}
mkdir yearly

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly', msg="A saját könyvtárában nincs `yearly` nevű könyvtár. Hozza létre a `mkdir yearly` paranccsal!")
)
```

***

```yaml
type: ConsoleExercise
key: 013a5ff2dc
xp: 25
```

`@instructions`
Mivel a `yearly` könyvtár már létezik,
hozz létre benne egy újabb, `2017` nevű könyvtárat
anélkül, hogy kilépnél a saját főkönyvtáradból.

`@hint`
Használj relatív elérési utat a létrehozni kívánt alkönyvtárhoz.

`@solution`
```{shell}
mkdir yearly/2017

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly/2017',
            msg="Nem található '2017' nevű könyvtár a '/home/repl/yearly' könyvtárban. Ezt a könyvtárat létrehozhatja a `yearly/2017` relatív útvonal használatával.")
)
Ex().success_msg("Szuper! Zárjuk le ezt a fejezetet egy olyan feladattal, amely megismétli néhány fogalmát!")
```

---

## Összefoglalás

```yaml
type: BulletConsoleExercise
key: b1990e9a42
xp: 100
```

Adatelemzés közben gyakran keletkeznek ideiglenes fájlok.
Ahelyett, hogy ezeket a saját mappádban tárolnád,
elhelyezheted őket a `/tmp` mappában,
ahová az emberek és a programok gyakran teszik azokat a fájlokat, amelyekre csak rövid ideig van szükség.
(Vedd figyelembe, hogy a `/tmp` közvetlenül a gyökérkönyvtár, azaz a `/` alatt található,
*nem* a saját mappád alatt.)
Ebből az összefoglaló gyakorlatból megtudod, hogyan kell ezt csinálni.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: ConsoleExercise
key: 59781bc43b
xp: 25
```

`@instructions`
A `cd` paranccsal lépj be a `/tmp` mappába.

`@hint`
Ne feledd, hogy a `cd` a „change directory" (könyvtárváltás) rövidítése, és hogy az abszolút elérési út '/' jellel kezdődik.

`@solution`
```{shell}
cd /tmp

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/tmp'),
  has_code('cd +/tmp', incorrect_msg = 'Rossz könyvtárban tartózkodik. Használja a `cd` parancsot a `/tmp` könyvtárba való váltáshoz.')
)
```

***

```yaml
type: ConsoleExercise
key: 7e6ada440d
xp: 25
```

`@instructions`
Listázd ki a `/tmp` tartalmát úgy, hogy *nem* írsz be mappanevet.

`@hint`
Ha nem adsz meg mappanevet az `ls` parancsnak, akkor az aktuális mappa tartalmát mutatja meg.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/tmp"),
    has_code("ls", incorrect_msg = "Nem hívta meg az `ls` parancsot a fájllista előállításához."),
    check_correct(
      has_expr_output(strict=True),
      has_code("^\s*ls\s*$", incorrect_msg = "A parancsa nem a megfelelő fájllistát generálta. Használja az `ls` parancsot további kapcsolók nélkül`.")
    )
)
```

***

```yaml
type: ConsoleExercise
key: edaf1bcf96
xp: 25
```

`@instructions`
Hozz létre egy új, `scratch` nevű mappát a `/tmp` mappán belül.

`@hint`
Mappák létrehozásához használd az `mkdir` parancsot.

`@solution`
```{shell}
mkdir scratch

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/tmp'),
    check_correct(
      has_dir('/tmp/scratch'),
      has_code('mkdir +scratch', incorrect_msg="Nem található 'scratch' könyvtár a '/tmp' alatt. Győződjön meg róla, hogy helyesen használja a `mkdir` parancsot.")
    )
)
```

***

```yaml
type: ConsoleExercise
key: a904a3a719
xp: 25
```

`@instructions`
Mozgasd a `/home/repl/people/agarwal.txt` fájlt a `/tmp/scratch` mappába.
Javasoljuk, hogy a saját mappádhoz a `~` rövidítést, a másodikhoz pedig relatív elérési utat használj az abszolút elérési út helyett.

`@hint`


`@solution`
```{shell}
mv ~/people/agarwal.txt scratch

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/tmp'),
    check_file('/tmp/scratch/agarwal.txt', missing_msg="Nem található az 'agarwal.txt' fájl a '/tmp/scratch' könyvtárban. Használja a `mv` parancsot úgy, hogy első paraméterként a `~/people/agarwal.txt` fájlt, második paraméterként pedig a `scratch` könyvtárat adja meg.")
)
Ex().success_msg("Ezzel véget ért a Bevezetés a Shell használatába tanfolyam 1. fejezete! Siessen a következő fejezethez, hogy többet megtudjon az adatok kezeléséről!")
```
