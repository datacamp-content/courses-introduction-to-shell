---
title: Práca s dátami
description: >-
  Príkazy z predchádzajúcej kapitoly vám umožnili presúvať veci v súborovom
  systéme. Táto kapitola vám ukáže, ako pracovať s dátami v týchto súboroch.
  Nástroje, ktoré použijeme, sú pomerne jednoduché, no tvoria solídne stavebné
  kamene.
lessons:
  - nb_of_exercises: 12
    title: Ako môžem zobraziť obsah súboru?
---

## ako môžem zobraziť obsah súboru?

```yaml
type: ConsoleExercise
key: 8acc09ede3
xp: 100
```

skôr než súbory premenujete alebo odstránite,
oplatí sa pozrieť na ich obsah.
najjednoduchší spôsob je použiť `cat`,
ktorý jednoducho vypíše obsah súborov na obrazovku.
(názov je skratkou slova „concatenate", teda „spojiť dokopy",
pretože postupne vypíše všetky súbory, ktorých názvy mu zadáte, jeden za druhým.)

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
vypíšte obsah súboru `course.txt` na obrazovku.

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
    has_expr_output(incorrect_msg="Váš príkaz nevygeneroval správny výstup. Použili ste `cat` nasledovaný názvom súboru, `course.txt`?")
)
Ex().success_msg("Výborne! Pozrime sa na ďalšie spôsoby, ako zobraziť obsah súboru.")
```

---

## ako môžem zobraziť obsah súboru po častiach?

```yaml
type: ConsoleExercise
key: d8a30a3f81
xp: 100
```

na vypísanie veľkých súborov môžete použiť `cat` a výstup si potom prechádzať posúvaním,
ale väčšinou je pohodlnejšie výstup **stránkovať**.
pôvodný príkaz, ktorý to robil, sa volal `more`,
ale nahradil ho výkonnejší príkaz `less`.
(takéto pomenovanie je v unixovom svete považované za humor.)
keď príkazom `less` zobrazíte súbor,
naraz sa zobrazí jedna stránka;
medzerníkom sa posúvate o stránku ďalej a stlačením `q` ukončíte zobrazenie.

ak príkazu `less` zadáte názvy viacerých súborov,
môžete napísať `:n` (dvojbodka a malé písmeno „n") na presun na ďalší súbor,
`:p` na návrat k predchádzajúcemu,
alebo `:q` na ukončenie.

poznámka: ak si pozriete riešenia cvičení, ktoré používajú `less`,
uvidíte na konci ešte jeden príkaz, ktorý stránkovanie *vypne*,
aby sme mohli vaše riešenia efektívne otestovať.

`@instructions`
pomocou `less seasonal/spring.csv seasonal/summer.csv` zobrazte tieto dva súbory v danom poradí.
medzerníkom sa posúvajte o stránku nižšie, pomocou `:n` prejdite na druhý súbor a pomocou `:q` ukončite zobrazenie.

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
                 incorrect_msg='Použite `less` a názvy súborov. Nezabudnite, že `:n` vás presunie na ďalší súbor.'),
        has_code(r'\s*less\s+seasonal/summer\.csv\s+seasonal/spring\.csv\s*')
    )
)
```

---

## Ako si môžem pozrieť začiatok súboru?

```yaml
type: MultipleChoiceExercise
key: 82bdc9af65
lang: shell
xp: 50
skills:
  - 1
```

Keď dostanú dátoví vedci novú množinu dát na analýzu, prvé, čo zvyčajne urobia,
je zistiť, aké polia obsahuje a aké hodnoty tieto polia nadobúdajú.
Ak bola množina dát exportovaná z databázy alebo tabuľkového procesora,
často býva uložená vo formáte **hodnoty oddelené čiarkou** (CSV).
Rýchly spôsob, ako zistiť, čo obsahuje, je pozrieť sa na prvých pár riadkov.

V shelli to môžete urobiť pomocou príkazu `head`.
Ako napovedá jeho názov,
vypíše prvých pár riadkov súboru
(pričom „pár" znamená 10),
takže príkaz:

```{shell}
head seasonal/summer.csv
```

zobrazí:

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

Čo urobí príkaz `head`, ak súbor nemá 10 riadkov?
(Zistite to tak, že si pomocou neho pozriete začiatok súboru `people/agarwal.txt`.)

`@possible_answers`
- Vypíše chybové hlásenie, pretože súbor je príliš krátky.
- Zobrazí toľko riadkov, koľko ich súbor obsahuje.
- Zobrazí dostatok prázdnych riadkov, aby ich bolo spolu 10.

`@hint`
Aké správanie by bolo najužitočnejšie?

`@pre_exercise_code`
```{python}

```

`@sct`
```{shell}
Ex().has_chosen(2, ["Nesprávne: to nie je najužitočnejšia vec, ktorú by to mohlo urobiť.",
                    "Správne!",
                    "Nesprávne: to by sa nedalo rozlíšiť od súboru, ktorý končí množstvom prázdnych riadkov."])
```

---

## Ako môžem písať menej?

```yaml
type: BulletConsoleExercise
key: 0b7b8ca8f7
xp: 100
```

Jedným z mocných nástrojov shellu je **dopĺňanie tabulátorom**.
Ak začnete písať názov súboru a potom stlačíte kláves tab,
shell sa pokúsi cestu automaticky doplniť.
Napríklad,
ak napíšete `sea` a stlačíte tab,
doplní názov priečinka `seasonal/` (s lomkou na konci).
Ak potom napíšete `a` a stlačíte tab,
doplní cestu na `seasonal/autumn.csv`.

Ak je cesta nejednoznačná,
napríklad `seasonal/s`,
druhé stlačenie tabulátora zobrazí zoznam možností.
Keď napíšete ešte jeden alebo dva znaky, aby bola cesta presnejšia,
a znova stlačíte tab,
doplní sa zvyšok názvu.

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
Spustite `head seasonal/autumn.csv` bez toho, aby ste napísali celý názov súboru.

`@hint`
Napíšte toľko z cesty, koľko potrebujete, stlačte tab a opakujte.

`@solution`
```{shell}
head seasonal/autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Kontrolóru sa nepodarilo nájsť správny výstup vo vašom príkaze. Ste si istí, že ste zavolali `head` na `seasonal/autumn.csv`?")
)
```

***

```yaml
type: ConsoleExercise
key: e249266733
xp: 50
```

`@instructions`
Spustite `head seasonal/spring.csv` bez toho, aby ste napísali celý názov súboru.

`@hint`
Napíšte toľko z cesty, koľko potrebujete, stlačte tab a opakujte.

`@solution`
```{shell}
head seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Kontrolóru sa nepodarilo nájsť správny výstup vo vašom príkaze. Ste si istí, že ste zavolali `head` na `seasonal/spring.csv`?")
)
Ex().success_msg("Dobrá práca! Keď si zvyknete používať dopĺňanie tabulátorom, ušetríte si tým veľa času!")
```

---

## ako môžem ovládať, čo príkazy robia?

```yaml
type: ConsoleExercise
key: 9eb608f6c9
xp: 100
```

nie vždy budete chcieť vidieť prvých 10 riadkov súboru,
preto vám shell umožňuje zmeniť správanie príkazu `head`
pomocou **prepínača príkazového riadka** (skrátene len „prepínač").
ak spustíte príkaz:

```{shell}
head -n 3 seasonal/summer.csv
```

`head` zobrazí iba prvé tri riadky súboru.
ak spustíte `head -n 100`,
zobrazí prvých 100 riadkov (za predpokladu, že ich toľko súbor má),
a podobne aj pri iných hodnotách.

názov prepínača zvyčajne naznačuje jeho účel
(napríklad `-n` má signalizovať „**n**umber of lines", teda počet riadkov).
prepínače príkazov nemusia mať tvar `-` a za ním jedno písmeno,
ale ide o bežne používaný spôsob zápisu.

poznámka: za dobrý štýl sa považuje uvádzať všetky prepínače *pred* názvami súborov,
preto v tomto kurze
uznávame iba odpovede, ktoré to dodržiavajú.

`@instructions`
zobrazte prvých 5 riadkov súboru `winter.csv` v priečinku `seasonal`.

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
        has_expr_output(incorrect_msg="Ste si istý/istá, že voláte `head` na súbore `seasonal/winter.csv`?"),
        has_expr_output(strict=True, incorrect_msg="Ste si istý/istá, že ste použili príznak `-n 5`?")
    ),
    check_not(has_output("2017-02-17,incisor"), incorrect_msg = "Ste si istý/istá, že ste použili príznak `-n 5`?")
)
Ex().success_msg("Výborne! Vďaka tejto technike zabránite tomu, aby sa váš shell „zrútil“, ak si chcete pozrieť väčšie textové súbory.")
```

---

## Ako môžem vypísať všetko, čo sa nachádza v priečinku?

```yaml
type: ConsoleExercise
key: f830d46419
xp: 100
```

Ak chcete vidieť všetko, čo sa nachádza v priečinku,
bez ohľadu na to, ako hlboko je vnorené,
môžete príkazu `ls` zadať príznak `-R`
(čo znamená „rekurzívne").
Ak použijete `ls -R` vo svojom domovskom priečinku,
uvidíte niečo takéto:

```
backup          course.txt      people          seasonal

./backup:

./people:
agarwal.txt

./seasonal:
autumn.csv      spring.csv      summer.csv      winter.csv
```

Týmto sa zobrazia všetky súbory a priečinky na aktuálnej úrovni,
potom všetko v každom podpriečinku
a tak ďalej.

`@instructions`
Aby ste ľahšie rozlíšili, čo je čo,
príkaz `ls` má ďalší príznak `-F`, ktorý za názov každého priečinka vypíše `/`
a za názov každého spustiteľného programu `*`.
Spustite `ls` s oboma príznakmi, `-R` a `-F`, a absolútnou cestou k svojmu domovskému priečinku,
aby ste videli všetko, čo obsahuje.
(Na poradí príznakov nezáleží, no názov priečinka musí byť na konci.)

`@hint`
Svoj domovský priečinok môžete určiť pomocou `~` alebo `.`, prípadne jeho absolútnej cesty.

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
  has_expr_output(incorrect_msg='Použite buď `ls -R -F`, alebo `ls -F -R` a cestu `/home/repl`.'),
  has_expr_output(expr = "ls -R -F .", incorrect_msg='Použite buď `ls -R -F`, alebo `ls -F -R` a cestu `/home/repl`.')
)
Ex().success_msg("To je celkom slušný prehľad, však?")
```

---

## Ako získam pomoc k príkazu?

```yaml
type: BulletConsoleExercise
key: 7b90b8a7cd
xp: 100
```

Aby ľudia zistili, čo jednotlivé príkazy robia,
kedysi používali príkaz `man`
(skratka anglického slova „manual").
napríklad príkaz `man head` zobrazí tieto informácie:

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

príkaz `man` automaticky spustí program `less`,
takže možno budete musieť stláčať medzerník, aby ste mohli prechádzať informáciami,
a napísať `:q`, ak chcete skončiť.

Jednoriadkový popis pod `NAME` vám stručne povie, čo príkaz robí,
a zhrnutie pod `SYNOPSIS` uvádza všetky prepínače, ktorým príkaz rozumie.

Všetko, čo je voliteľné, je zobrazené v hranatých zátvorkách `[...]`,
alternatívy „buď, alebo" sú oddelené znakom `|`,
a veci, ktoré sa môžu opakovať, sú znázornené pomocou `...`,
takže návod k príkazu `head` vám hovorí, že môžete *buď* zadať počet riadkov pomocou `-n`,
*alebo* počet bajtov pomocou `-c`,
a že môžete zadať ľubovoľný počet názvov súborov.

Problémom unixového návodu je, že musíte vedieť, čo hľadáte.
Ak to neviete,
môžete hľadať na [Stack Overflow](https://stackoverflow.com/),
položiť otázku na slackových kanáloch DataCamp,
alebo sa pozrieť do sekcie `SEE ALSO` pri príkazoch, ktoré už poznáte.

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
Prečítajte si návod k príkazu `tail` a zistite, čo spôsobí znak `+` pred číslom použitým s prepínačom `-n`.
(Nezabudnite, že stláčaním medzerníka sa posúvate nižšie a príkazom `q` ukončíte zobrazenie.)

`@hint`
Pamätajte: `man` je skratka slova „manual".

`@solution`
```{shell}
# Run the following command *without* '| cat':
man tail | cat

```

`@sct`
```{python}
Ex().has_code(r'\s*man\s+tail.*', incorrect_msg='Použite `man` a názov príkazu.')
```

***

```yaml
type: ConsoleExercise
key: 6a07958ae0
xp: 50
```

`@instructions`
Použite `tail` s prepínačom `-n +7` na zobrazenie všetkých riadkov súboru `seasonal/spring.csv` *okrem* prvých šiestich.

`@hint`
Pred číslo riadkov, ktoré chcete zobraziť, použite znak plus (+).

`@solution`
```{shell}
tail -n +7 seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_output('2017-09-07,molar', incorrect_msg="Volali ste `tail` na súbore `seasonal/spring.csv`?"),
    has_expr_output(strict=True, incorrect_msg="Ste si istý, že ste použili príznak `-n +7`?")
)
```

---

## ako môžem vybrať stĺpce zo súboru?

```yaml
type: MultipleChoiceExercise
key: 925e9d645a
xp: 50
```

príkazy `head` a `tail` vám umožňujú vybrať riadky z textového súboru.
ak chcete vybrať stĺpce,
môžete použiť príkaz `cut`.
má niekoľko možností (preskúmajte ich pomocou `man cut`),
ale najbežnejšia je niečo v tomto zmysle:

```{shell}
cut -f 2-5,8 -d , values.csv
```

čo znamená
„vyberte stĺpce 2 až 5 a stĺpec 8,
pričom ako oddeľovač použite čiarku".
`cut` používa `-f` (z anglického „fields", teda polia) na určenie stĺpcov
a `-d` (z anglického „delimiter", teda oddeľovač) na určenie oddeľovača.
tento druhý parameter musíte zadať, pretože niektoré súbory môžu na oddeľovanie stĺpcov používať medzery, tabulátory alebo dvojbodky.

<hr>

aký príkaz vyberie prvý stĺpec (obsahujúci dátumy) zo súboru `spring.csv`?

`@possible_answers`
- `cut -d , -f 1 seasonal/spring.csv`
- `cut -d, -f1 seasonal/spring.csv`
- obe uvedené možnosti.
- ani jedna z uvedených možností, pretože `-f` musí byť pred `-d`.

`@hint`
na poradí prepínačov nezáleží.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Áno, ale to nie je všetko', 'Áno, ale to nie je všetko', 'Správne! Pridanie medzery za príznak je dobrý štýl, ale nie je povinné.', 'Nie, na poradí príznakov nezáleží'])
```

---

## Čo nedokáže príkaz cut?

```yaml
type: MultipleChoiceExercise
key: b9bb10ae87
xp: 50
```

Príkaz `cut` je dosť jednoduchý.
Nerozumie napríklad reťazcom v úvodzovkách.
Ak je napríklad váš súbor takýto:

```
Name,Age
"Johel,Ranjit",28
"Sharma,Rupinder",26
```

potom:

```{shell}
cut -f 2 -d , everyone.csv
```

vytvorí:

```
Age
Ranjit"
Rupinder"
```

namiesto veku všetkých osôb,
pretože bude považovať čiarku medzi priezviskom a krstným menom za oddeľovač stĺpcov.

<hr>

Aký je výstup príkazu `cut -d : -f 2-4` pre riadok:

```
first:second:third:
```

(všimnite si dvojbodku na konci)

`@possible_answers`
- `second`
- `second:third`
- `second:third:`
- Nič z vyššie uvedeného, pretože tam nie sú štyri polia.

`@hint`
Dávajte pozor na dvojbodku na konci.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Nie, to nie je všetko.', 'Nie, to nie je všetko.', 'Správne! Koncová dvojbodka vytvára prázdne štvrté pole.', 'Nie, `cut` robí, čo môže.'])
```

---

## ako môžem opakovať príkazy?

```yaml
type: TabConsoleExercise
key: 32c0d30049
xp: 100
```

jednou z najväčších výhod shellu je to,
že vám umožňuje jednoducho zopakovať už vykonané úkony.
ak spustíte nejaké príkazy,
môžete sa cez ne vrátiť pomocou šípky nahor.
na úpravu príkazov môžete použiť aj šípky doľava a doprava a kláves delete.
stlačením klávesu enter potom spustíte upravený príkaz.

ešte lepšie je, že `history` vypíše zoznam príkazov, ktoré ste nedávno spustili.
pred každým z nich je poradové číslo, vďaka ktorému je jednoduché znovu spustiť konkrétny príkaz:
stačí napísať `!55` a znovu sa spustí 55. príkaz vo vašej histórii (ak ich máte toľko).
príkaz môžete znovu spustiť aj tak, že napíšete výkričník a za ním názov príkazu,
napríklad `!head` alebo `!cut`,
čím sa znovu spustí posledné použitie daného príkazu.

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
spustite `head summer.csv` vo svojom domovskom priečinku (malo by to zlyhať).

`@hint`
dopĺňanie tabulátorom nebude fungovať, ak neexistuje zodpovedajúci názov súboru.

`@solution`
```{shell}
head summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_code(r'\s*head\s+summer.csv\s*', incorrect_msg="Použite `head` a názov súboru `summer.csv`. Nerobte si starosti, ak to zlyhá. Malo by to tak byť.")
)
```

***

```yaml
type: ConsoleExercise
key: cba6bf99a5
xp: 20
```

`@instructions`
prejdite do priečinka `seasonal`.

`@hint`
nezabudnite, že `cd` znamená „change directory" (zmeniť priečinok).

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Ak je váš aktuálny pracovný adresár (zistíte pomocou `pwd`) `/home/repl`, môžete sa presunúť do priečinka `seasonal` pomocou `cd seasonal`.")
)
```

***

```yaml
type: ConsoleExercise
key: 74f5c8d2fc
xp: 20
```

`@instructions`
znovu spustite príkaz `head` pomocou `!head`.

`@hint`
medzi `!` a tým, čo nasleduje, nepíšte žiadnu medzeru.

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
                        incorrect_msg='Na zopakovanie príkazu `head` použite `!head`.'),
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
pomocou `history` sa pozrite, čo ste doteraz urobili.

`@hint`
všimnite si, že `history` zobrazuje najnovšie príkazy ako posledné, takže po dokončení zostanú na obrazovke.

`@solution`
```{shell}
history

```

`@sct`
```{python}
Ex().has_code(r'history', incorrect_msg='Použite `history` bez príznakov na získanie zoznamu predchádzajúcich príkazov.')
```

***

```yaml
type: ConsoleExercise
key: 0629b2adf3
xp: 20
```

`@instructions`
znovu spustite `head` pomocou `!` nasledovaného číslom príkazu.

`@hint`
medzi `!` a tým, čo nasleduje, *nepíšte* žiadnu medzeru.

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
                        incorrect_msg='Použili ste `!<a_number>` na opätovné spustenie posledného príkazu `head` z histórie?'),
        # The head cmd should appear twice, at positions 1 and 3, though this will change 
        # if the student typed a wrong answer.
        # Since we're also checking output, this should be niche enough to ignore.
        has_code(r'!3'),
        has_code(r'!1') 
    )
)
Ex().success_msg("Výborne! Poďme na ďalšie!")
```

---

## ako môžem vybrať riadky obsahujúce konkrétne hodnoty?

```yaml
type: BulletConsoleExercise
key: adf1516acf
xp: 100
```

`head` a `tail` vyberajú riadky,
`cut` vyberá stĺpce
a `grep` vyberá riadky podľa toho, čo obsahujú.
vo svojej najjednoduchšej podobe
`grep` zoberie kúsok textu a za ním jeden alebo viac názvov súborov
a vypíše všetky riadky v týchto súboroch, ktoré daný text obsahujú.
napríklad
`grep bicuspid seasonal/winter.csv`
vypíše riadky zo súboru `winter.csv`, ktoré obsahujú „bicuspid".

`grep` dokáže vyhľadávať aj podľa vzorov;
tým sa budeme venovať v ďalšom kurze.
teraz je dôležitejšie spoznať niektoré bežnejšie prepínače príkazu `grep`:

- `-c`: vypíše počet zhodných riadkov namiesto samotných riadkov
- `-h`: pri prehľadávaní viacerých súborov *nevypisuje* ich názvy
- `-i`: ignoruje veľkosť písmen (napríklad „Regression" a „regression" považuje za zhodu)
- `-l`: vypíše názvy súborov obsahujúcich zhody namiesto samotných zhôd
- `-n`: vypíše čísla riadkov so zhodou
- `-v`: obráti zhodu, teda zobrazí iba riadky, ktoré zhodu *neobsahujú*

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
Vypíšte obsah všetkých riadkov obsahujúcich slovo `molar` v súbore `seasonal/autumn.csv`
spustením jediného príkazu, keď sa nachádzate v domovskom priečinku. Nepoužívajte žiadne prepínače.

`@hint`
Použite `grep` so slovom, ktoré hľadáte, a názvom súboru (alebo súborov), v ktorom sa má hľadať.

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
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("molar", incorrect_msg = "Vyhľadali ste výraz `molar`?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "Vyhľadávali ste v súbore `seasonal/autumn.csv`?")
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
Obráťte zhodu a nájdite všetky riadky, ktoré *neobsahujú* slovo `molar` v súbore `seasonal/spring.csv`, a zobrazte ich čísla riadkov.
nezabudnite, že je dobrým zvykom uvádzať všetky prepínače *pred* ostatnými hodnotami, ako sú názvy súborov alebo hľadaný výraz „molar".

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
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("-v", incorrect_msg = "Invertovali ste zhodu pomocou `-v`?"),
      has_code("-n", incorrect_msg = "Zobrazili ste čísla riadkov pomocou `-n`?"),
      has_code("molar", incorrect_msg = "Vyhľadali ste `molar`?"),
      has_code("seasonal/spring.csv", incorrect_msg = "Prehľadali ste súbor `seasonal/spring.csv`?")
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
Spočítajte, koľko riadkov obsahuje slovo `incisor` v súboroch `autumn.csv` a `winter.csv` dohromady.
(opäť spustite jediný príkaz z domovského priečinka.)

`@hint`
Nezabudnite použiť prepínač `-c` s `grep` na spočítanie riadkov.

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
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("-c", incorrect_msg = "Získali ste počty pomocou `-c`?"),
      has_code("incisor", incorrect_msg = "Hľadali ste `incisor`?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "Prehľadali ste súbor `seasonal/autumn.csv`?"),
      has_code("seasonal/winter.csv", incorrect_msg = "Prehľadali ste súbor `seasonal/winter.csv`?")
    )
  )
)
```

---

## Prečo nie je vždy bezpečné zaobchádzať s dátami ako s textom?

```yaml
type: MultipleChoiceExercise
key: 11914639fc
xp: 50
```

Sekcia `SEE ALSO` v manuálovej stránke príkazu `cut` odkazuje na príkaz `paste`, ktorý možno použiť na spájanie dátových súborov namiesto ich rozdeľovania.

<hr>

Prečítajte si manuálovú stránku príkazu `paste` a potom ho spustite, aby ste spojili dátové súbory za jeseň a zimu do jednej tabuľky, pričom ako oddeľovač použite čiarku. Čo je na takomto výstupe z pohľadu dátovej analýzy nesprávne?

`@possible_answers`
- Hlavičky stĺpcov sa opakujú.
- Posledných pár riadkov má nesprávny počet stĺpcov.
- Niektoré dáta zo súboru `winter.csv` chýbajú.

`@hint`
Ak by ste výstup príkazu `paste` rozdelili príkazom `cut` s čiarkou ako oddeľovačom, dal by to správny výsledok?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = 'Áno, ale nejde nevyhnutne o chybu.'
correct2 = 'Správne: spojením riadkov so stĺpcami vznikne na začiatku iba jeden prázdny stĺpec, nie dva.'
err3 = 'Nie, všetky zimné údaje sú tam.'
Ex().has_chosen(2, [err1, correct2, err3])
```
