---
title: Dávkové spracovanie
description: >-
  Väčšina príkazov shellu dokáže spracovať viacero súborov naraz. Táto kapitola
  vám ukáže, ako to isté dosiahnuť vo vlastných reťazcoch príkazov. Popri tom
  uvidíte, ako shell používa premenné na ukladanie informácií.
lessons:
  - nb_of_exercises: 10
    title: Ako shell ukladá informácie?
---

## Ako shell uchováva informácie?

```yaml
type: MultipleChoiceExercise
key: e4d5f4adea
xp: 50
```

podobne ako iné programy, aj shell uchováva informácie v premenných.
niektoré z nich, nazývané **premenné prostredia**,
sú dostupné po celý čas.
názvy premenných prostredia sa bežne píšu veľkými písmenami
a niekoľko najčastejšie používaných je uvedených nižšie.

| Premenná | Účel                               | Hodnota                |
|----------|-------------------------------------|-------------------------|
| `HOME`   | domovský priečinok používateľa      | `/home/repl`            |
| `PWD `   | aktuálny pracovný priečinok          | rovnaká ako pri príkaze `pwd` |
| `SHELL`  | ktorý shellový program sa používa   | `/bin/bash`             |
| `USER`   | identifikátor používateľa           | `repl`                  |

ak chcete získať úplný zoznam (je pomerne dlhý),
zadajte v shelli príkaz `set`.

<hr>

pomocou `set` a `grep` spojených rúrou zobrazte hodnotu premennej `HISTFILESIZE`,
ktorá určuje, koľko starých príkazov sa ukladá do histórie príkazov.
aká je jej hodnota?

`@possible_answers`
- 10
- 500
- [2000]
- táto premenná neexistuje.

`@hint`
Na získanie potrebného riadku použite `set | grep HISTFILESIZE`.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nie: shell si uchováva viac histórie ako toľko."
err2 = "Nie: shell si uchováva viac histórie ako toľko."
correct3 = "Správne: shell v tomto systéme štandardne uchováva 2000 starých príkazov."
err4 = "Nie: premenná `HISTFILESIZE` tam je."
Ex().has_chosen(3, [err1, err2, correct3, err4])
```

---

## Ako vypíšem hodnotu premennej?

```yaml
type: ConsoleExercise
key: afae0f33a7
xp: 100
```

Jednoduchší spôsob, ako zistiť hodnotu premennej, je použiť príkaz `echo`, ktorý vypíše svoje argumenty. Ak napíšete

```{shell}
echo hello DataCamp!
```

vypíše sa

```
hello DataCamp!
```

Ak sa ho pokúsite použiť na vypísanie hodnoty premennej takto:

```{shell}
echo USER
```

vypíše sa názov premennej, `USER`.

Ak chcete získať hodnotu premennej, musíte pred ňu vložiť znak dolára `$`. Ak napíšete

```{shell}
echo $USER
```

vypíše sa

```
repl
```

Toto platí všade:
ak chcete získať hodnotu premennej s názvom `X`,
musíte napísať `$X`.
(Je to preto, aby shell vedel rozlíšiť, či myslíte „súbor s názvom X",
alebo „hodnotu premennej s názvom X".)

`@instructions`
Premenná `OSTYPE` obsahuje názov typu operačného systému, ktorý používate.
Vypíšte jej hodnotu pomocou `echo`.

`@hint`
Zavolajte `echo` s premennou `OSTYPE`, pred ktorú vložíte `$`.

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
            has_code('echo', incorrect_msg="Zavolali ste `echo`?"),
            has_code('OSTYPE', incorrect_msg="Vypísali ste premennú prostredia `OSTYPE`?"),
            has_code(r'\$OSTYPE', incorrect_msg="Uistite sa, že pred `OSTYPE` uvediete znak `$`.")
        )
    )
)
Ex().success_msg("Výborne ste vypísali premenné prostredia! Máte skvelý začiatok. Poďme pokračovať ďalej!")
```

---

## ako inak si shell ukladá informácie?

```yaml
type: BulletConsoleExercise
key: e925da48e4
xp: 100
```

druhý typ premennej sa nazýva **shellová premenná**,
čo je niečo ako lokálna premenná v programovacom jazyku.

ak chcete vytvoriť shellovú premennú,
stačí priradiť hodnotu k názvu:

```{shell}
training=seasonal/summer.csv
```

*bez* medzier pred alebo za znakom `=`.
keď to urobíte,
môžete hodnotu premennej skontrolovať pomocou:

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
definujte premennú s názvom `testing` a hodnotou `seasonal/winter.csv`.

`@hint`
medzi názvom premennej a jej hodnotou *nesmú* byť medzery.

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
#         incorrect_msg="Použili ste `testing=seasonal/winter.csv` na definovanie premennej `testing`?"
#     )
# )
Ex().multi(
    has_cwd('/home/repl'),
    multi(
        has_code('testing', incorrect_msg='Definovali ste shellovú premennú s názvom `testing`?'),
        has_code('testing=', incorrect_msg='Napísali ste `=` priamo za testing, bez medzier?'),
        has_code('=seasonal/winter\.csv', incorrect_msg='Nastavili ste hodnotu `testing` na `seasonal/winter.csv`?')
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
pomocou `head -n 1 SOMETHING` získajte prvý riadok súboru `seasonal/winter.csv`,
pričom namiesto názvu súboru použite hodnotu premennej `testing`.

`@hint`
nezabudnite použiť `$testing` namiesto iba `testing`
(znak `$` je potrebný na získanie hodnoty premennej).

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
    has_code(r'\$testing', incorrect_msg="Odkázali ste na premennú shellu pomocou `$testing`?"),
    check_correct(
        has_output('^Date,Tooth\s*$'),
        multi(
            has_code('head', incorrect_msg="Zavolali ste `head`?"),
            has_code('-n', incorrect_msg="Obmedzili ste počet riadkov pomocou `-n`?"),
            has_code(r'-n\s+1', incorrect_msg="Rozhodli ste sa ponechať 1 riadok pomocou `-n 1`?")     
        )
    )
)
Ex().success_msg("Skvelé! Pozrime sa, ako môžete jednoducho opakovať príkazy.")
```

---

## Ako môžem opakovať príkaz viackrát?

```yaml
type: ConsoleExercise
key: 920d1887e3
xp: 100
```

Premenné shellu sa používajú aj v **cykloch**,
ktoré opakujú príkazy viackrát.
Ak spustíme tento príkaz:

```{shell}
for filetype in gif jpg png; do echo $filetype; done
```

výsledkom bude:

```
gif
jpg
png
```

Všimnite si tieto veci týkajúce sa cyklu:

1. Štruktúra je `for` ...premenná... `in` ...zoznam... `; do` ...telo... `; done`
2. Zoznam vecí, ktoré má cyklus spracovať (v našom prípade slová `gif`, `jpg` a `png`).
3. Premenná, ktorá sleduje, s ktorou vecou cyklus práve pracuje (v našom prípade `filetype`).
4. Telo cyklu, ktoré vykonáva spracovanie (v našom prípade `echo $filetype`).

Všimnite si, že telo cyklu používa na získanie hodnoty premennej `$filetype`, a nie iba `filetype`,
presne tak ako pri akejkoľvek inej premennej shellu.
Všimnite si tiež, kam patria bodkočiarky:
prvá sa nachádza medzi zoznamom a kľúčovým slovom `do`
a druhá medzi telom cyklu a kľúčovým slovom `done`.

`@instructions`
Upravte cyklus tak, aby vypísal:

```
docx
odt
pdf
```

Ako názov premennej cyklu použite `filetype`.

`@hint`
Použite štruktúru kódu z úvodného textu, pričom typy súborov pre obrázky nahraďte typmi súborov pre dokumenty.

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
      has_code('for', incorrect_msg='Zavolali ste `for`?'),
      has_code('filetype', incorrect_msg='Použili ste `filetype` ako premennú cyklu?'),
      has_code('in', incorrect_msg='Použili ste `in` pred zoznamom typov súborov?'),
      has_code('docx odt pdf', incorrect_msg='Prešli ste cyklom cez `docx`, `odt` a `pdf` v tomto poradí?'),
      has_code(r'pdf\s*;', incorrect_msg='Vložili ste bodkočiarku za posledný prvok cyklu?'),
      has_code(r';\s*do', incorrect_msg='Použili ste `do` za prvou bodkočiarkou?'),
      has_code('echo', incorrect_msg='Zavolali ste `echo`?'),
      has_code(r'\$filetype', incorrect_msg='Vypísali ste `$filetype` pomocou echo?'),
      has_code(r'filetype\s*;', incorrect_msg='Vložili ste bodkočiarku za telo cyklu?'),
      has_code('; done', incorrect_msg='Ukončili ste to pomocou `done`?')
    )
  )
)
Ex().success_msg("Výborne, cyklus ste zvládli! Cykly sú skvelé, ak chcete tú istú vec urobiť stokrát alebo tisíckrát.")
```

---

## Ako môžem zopakovať príkaz pre každý súbor?

```yaml
type: ConsoleExercise
key: 8468b70a71
xp: 100
```

Pri písaní cyklu môžete vždy zadať názvy súborov, ktoré chcete spracovať,
ale zvyčajne je lepšie použiť zástupné znaky.
Skúste v konzole spustiť tento cyklus:

```{shell}
for filename in seasonal/*.csv; do echo $filename; done
```

Vypíše:

```
seasonal/autumn.csv
seasonal/spring.csv
seasonal/summer.csv
seasonal/winter.csv
```

pretože shell rozšíri `seasonal/*.csv` na zoznam štyroch názvov súborov
skôr, ako cyklus spustí.

`@instructions`
Upravte výraz so zástupným znakom na `people/*`,
aby cyklus vypísal názvy súborov v priečinku `people`
bez ohľadu na to, akú príponu majú alebo nemajú.
Ako názov premennej cyklu použite `filename`.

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
      has_code('for', incorrect_msg='Zavolali ste `for`?'),
      has_code('filename', incorrect_msg='Použili ste `filename` ako premennú cyklu?'),
      has_code('in', incorrect_msg='Použili ste `in` pred zoznamom typov súborov?'),
      has_code('people/\*', incorrect_msg='Zadali ste zoznam súborov pomocou `people/*`?'),
      has_code(r'people/\*\s*;', incorrect_msg='Vložili ste bodkočiarku za zoznam súborov?'),
      has_code(r';\s*do', incorrect_msg='Použili ste `do` za prvou bodkočiarkou?'),
      has_code('echo', incorrect_msg='Zavolali ste `echo`?'),
      has_code(r'\$filename', incorrect_msg='Vypísali ste `$filename` pomocou echo?'),
      has_code(r'filename\s*;', incorrect_msg='Vložili ste bodkočiarku za telo cyklu?'),
      has_code('; done', incorrect_msg='Ukončili ste cyklus pomocou `done`?')
    )
  )
)
Ex().success_msg("Slučkovo zaslučkované! Zástupné znaky a cykly tvoria mocnú kombináciu.")
```

---

## Ako môžem zaznamenať názvy množiny súborov?

```yaml
type: MultipleChoiceExercise
key: 153ca10317
xp: 50
```

Pri ukladaní zoznamu názvov súborov do premennej sa často používa výraz so zástupným znakom (wildcard).
Ak napríklad definujete `datasets` takto:

```{shell}
datasets=seasonal/*.csv
```

názvy súborov môžete neskôr zobraziť pomocou:

```{shell}
for filename in $datasets; do echo $filename; done
```

Ušetríte tak písanie a znížite riziko chýb.

<hr>

Ak vo svojom domovskom priečinku spustíte tieto dva príkazy,
koľko riadkov výstupu vypíšu?

```{shell}
files=seasonal/*.csv
for f in $files; do echo $f; done
```

`@possible_answers`
- Žiadny: keďže `files` je definovaný na samostatnom riadku, v druhom riadku nemá žiadnu hodnotu.
- Jeden: slovo „files".
- Štyri: názvy všetkých štyroch sezónnych dátových súborov.

`@hint`
Pamätajte, že samotné `X` je len „X", zatiaľ čo `$X` je hodnota premennej `X`.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nie: premennú nemusíte definovať na rovnakom riadku, na ktorom ju používate."
err2 = "Nie: tento príklad definuje a používa premennú `files` v rovnakom shelli."
correct3 = "Správne. Tento príkaz je ekvivalentný príkazu `for f in seasonal/*.csv; do echo $f; done`."
Ex().has_chosen(3, [err1, err2, correct3])
```

---

## Názov premennej oproti jej hodnote

```yaml
type: PureMultipleChoiceExercise
key: 4fcfb63c4f
xp: 50
```

Bežnou chybou je zabudnúť použiť `$` pred názvom premennej.
Ak to spravíte,
shell použije názov, ktorý ste zadali,
a nie hodnotu danej premennej.

Častejšou chybou skúsených používateľov je preklep v názve premennej.
Napríklad,
ak definujete `datasets` takto:

```{shell}
datasets=seasonal/*.csv
```

a potom napíšete:

```{shell}
echo $datsets
```

shell nič nevypíše,
pretože `datsets` (bez druhého „a") nie je definovaná.

<hr>

Ak by ste tieto dva príkazy spustili vo svojom domovskom priečinku,
aký výstup by sa vypísal?

```{shell}
files=seasonal/*.csv
for f in files; do echo $f; done
```

(Pred odpoveďou si pozorne prečítajte prvú časť cyklu.)

`@hint`
Pamätajte, že samotné `X` je len „X", zatiaľ čo `$X` je hodnota premennej `X`.

`@possible_answers`
- [Jeden riadok: slovo „files".]
- Štyri riadky: názvy všetkých štyroch sezónnych dátových súborov.
- Štyri prázdne riadky: premenná `f` nemá priradenú hodnotu.

`@feedback`
- Správne: cyklus používa `files` namiesto `$files`, takže zoznam pozostáva zo slova „files".
- Nesprávne: cyklus používa `files` namiesto `$files`, takže zoznam pozostáva zo slova „files", a nie z rozbalenej hodnoty `files`.
- Nesprávne: premenná `f` sa definuje automaticky v cykle `for`.

---

## Ako môžem v jednom cykle spustiť viacero príkazov?

```yaml
type: ConsoleExercise
key: 39b5dcf81a
xp: 100
```

Vypisovanie názvov súborov sa hodí na ladenie,
ale skutočným zmyslom cyklov je vykonávať operácie s viacerými súbormi naraz.
Tento cyklus vypíše druhý riadok z každého dátového súboru:

```{shell}
for file in seasonal/*.csv; do head -n 2 $file | tail -n 1; done
```

Má rovnakú štruktúru ako ostatné cykly, ktoré ste už videli:
jediný rozdiel je v tom, že jeho telo tvorí kombinácia dvoch príkazov namiesto jedného.

`@instructions`
Napíšte cyklus, ktorý vypíše posledný záznam z júla 2017 (`2017-07`) v každom súbore so sezónnymi dátami. Mal by vytvoriť výstup podobný tomuto:

```{shell}
grep 2017-07 seasonal/winter.csv | tail -n 1
```

ale pre **_každý_** sezónny súbor zvlášť. Ako názov cyklovej premennej použite `file` a nezabudnite prechádzať zoznam súborov `seasonal/*.csv` (_namiesto „seasonal/winter.csv" ako v príklade_).

`@hint`
Telo cyklu tvorí príkaz grep uvedený v pokynoch, pričom `seasonal/winter.csv` nahradíte výrazom `$file`.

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
  has_code('for', incorrect_msg='Použili ste `for`?'),
  check_correct(
    has_expr_output(),
    multi(
      has_code('file', incorrect_msg='Použili ste `file` ako premennú cyklu?'),
      has_code('in', incorrect_msg='Použili ste `in` pred zoznamom súborov?'),
      has_code('seasonal/\*', incorrect_msg='Uviedli ste zoznam súborov pomocou `seasonal/*`?'),
      has_code(r'seasonal\/\*\.csv\s*;', incorrect_msg='Vložili ste bodkočiarku za zoznam súborov?'),
      has_code(r';\s*do', incorrect_msg='Použili ste `do` po prvej bodkočiarke?'),
      has_code('grep', incorrect_msg='Použili ste `grep`?'),
      has_code('2017-07', incorrect_msg='Hľadali ste zhodu s `2017-07`?'),
      has_code(r'\$file', incorrect_msg='Použili ste `$file` ako názov premennej cyklu?'),
      has_code(r'file\s*|', incorrect_msg='Použili ste rúru (pipe) na spojenie druhého príkazu?'),
      has_code(r'tail\s*-n\s*1', incorrect_msg='Použili ste `tail -n 1` na vypísanie poslednej položky každého hľadania v druhom príkaze?'),
      has_code('; done', incorrect_msg='Ukončili ste príkaz pomocou `done`?')
    )
  )
)

Ex().success_msg("Slučkovanie v plnej sile! Zástupné znaky a slučky tvoria mocnú kombináciu.")
```

---

## prečo nepoužívať medzery v názvoch súborov?

```yaml
type: PureMultipleChoiceExercise
key: b974b7f45a
xp: 50
```

keď pracujete v grafickom prieskumníkovi súborov,
je jednoduché a logické dávať súborom viacslovné názvy ako `July 2017.csv`.
v shelli vám to však spôsobí problémy.
predstavte si napríklad, že chcete premenovať `July 2017.csv` na `2017 July data.csv`.
nemôžete napísať:

```{shell}
mv July 2017.csv 2017 July data.csv
```

pretože shellu to pripadá, akoby ste sa snažili presunúť
štyri súbory s názvami `July`, `2017.csv`, `2017` a `July` (znova)
do priečinka s názvom `data.csv`.
názvy súborov preto musíte uzavrieť do úvodzoviek,
aby ich shell spracoval ako jeden parameter:

```{shell}
mv 'July 2017.csv' '2017 July data.csv'
```

<hr>

ak máte dva súbory s názvami `current.csv` a `last year.csv`
(s medzerou v názve)
a napíšete:

```{shell}
rm current.csv last year.csv
```

čo sa stane:

`@hint`
čo by ste si mysleli, že sa stane, keby vám niekto ukázal tento príkaz a nevedeli by ste, aké súbory existujú?

`@possible_answers`
- shell vypíše chybové hlásenie, pretože `last` a `year.csv` neexistujú.
- shell vymaže súbor `current.csv`.
- [oboje z vyššie uvedeného.]
- nič sa nestane.

`@feedback`
- áno, ale to nie je všetko.
- áno, ale to nie je všetko.
- správne. Názvy súborov môžete uzavrieť do jednoduchých úvodzoviek `'` alebo dvojitých úvodzoviek `"`.
- žiaľ nie.

---

## Ako vykonať viacero príkazov v jednom cykle?

```yaml
type: MultipleChoiceExercise
key: f6d0530991
xp: 50
```

Cykly, ktoré ste doteraz videli, mali v tele vždy iba jeden príkaz alebo jednu rúru príkazov,
ale telo cyklu môže obsahovať ľubovoľný počet príkazov.
Ak chcete shellu naznačiť, kde jeden príkaz končí a začína ďalší,
musíte ich oddeliť bodkočiarkami:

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

predstavte si, že v predchádzajúcom cykle zabudnete bodkočiarku medzi príkazmi `echo` a `head`,
takže od shellu žiadate, aby spustil:

```{shell}
for f in seasonal/*.csv; do echo $f head -n 2 $f | tail -n 1; done
```

čo urobí shell?

`@possible_answers`
- vypíše chybové hlásenie.
- vypíše jeden riadok pre každý zo štyroch súborov.
- vypíše jeden riadok pre súbor `autumn.csv` (prvý súbor).
- vypíše posledný riadok z každého súboru.

`@hint`
Výstup príkazu `echo` môžete presmerovať cez rúru do príkazu `tail`.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Nie: cyklus sa spustí, len nebude robiť nič zmysluplné."
correct2 = "Áno: `echo` vytvorí jeden riadok, ktorý obsahuje názov súboru dvakrát, a ten potom `tail` skopíruje."
err3 = "Nie: cyklus sa spustí raz pre každý zo štyroch názvov súborov."
err4 = "Nie: vstupom príkazu `tail` je výstup príkazu `echo` pre každý názov súboru."
Ex().has_chosen(2, [err1, correct2, err3, err4])
```
