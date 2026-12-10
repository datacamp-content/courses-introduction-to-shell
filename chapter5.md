---
title: Vytváranie nových nástrojov
description: >-
  História príkazov vám umožňuje opakovať veci pomocou pár stlačení kláves a
  rúry vám umožňujú kombinovať existujúce príkazy a vytvárať tak nové. V tejto
  kapitole uvidíte, ako ísť o krok ďalej a vytvoriť si vlastné nové príkazy.
lessons:
  - nb_of_exercises: 9
    title: Ako môžem upraviť súbor?
---

## Ako môžem upraviť súbor?

```yaml
type: ConsoleExercise
key: 39eee3cfc0
xp: 100
```

Unix ponúka neprehľadné množstvo textových editorov.
V tomto kurze budeme používať jednoduchý editor s názvom Nano.
Ak napíšete `nano filename`,
otvorí sa súbor `filename` na úpravu
(alebo sa vytvorí, ak ešte neexistuje).
Môžete sa pohybovať pomocou šípok,
mazať znaky klávesom Backspace
a vykonávať ďalšie operácie pomocou kombinácií s klávesom Ctrl:

- `Ctrl` + `K`: vymaže riadok.
- `Ctrl` + `U`: obnoví vymazaný riadok.
- `Ctrl` + `O`: uloží súbor („O" znamená „output" – výstup). _Následne musíte stlačiť aj Enter, aby ste potvrdili názov súboru!_
- `Ctrl` + `X`: ukončí editor.

`@instructions`
Spustite `nano names.txt`, čím vytvoríte a upravíte nový súbor v domovskom priečinku,
a zadajte nasledujúce štyri riadky:

```
Lovelace
Hopper
Johnson
Wilson
```

Ak chcete uložiť napísaný text,
stlačte `Ctrl` + `O`, čím súbor zapíšete,
potom Enter na potvrdenie názvu súboru,
a nakoniec `Ctrl` + `X` na ukončenie editora.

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
patt = "Uviedli ste riadok `%s` v súbore `names.txt`? Použite znova `nano names.txt` na aktualizáciu súboru. Použite `Ctrl` + `O` na uloženie a `Ctrl` + `X` na ukončenie."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/names.txt').multi(
        has_code(r'Lovelace', incorrect_msg=patt%'Lovelace'),
        has_code(r'Hopper', incorrect_msg=patt%'Hopper'),
        has_code(r'Johnson', incorrect_msg=patt%'Johnson'),
        has_code(r'Wilson', incorrect_msg=patt%'Wilson')
    )
)
Ex().success_msg("Výborne! Poďme na ďalší!")
```

---

## ako si môžem zaznamenať, čo som práve urobil/a?

```yaml
type: BulletConsoleExercise
key: 80c3532985
xp: 100
```

keď robíte zložitú analýzu,
často si budete chcieť uchovať záznam použitých príkazov.
môžete na to využiť nástroje, ktoré už poznáte:

1. spustite `history`.
2. jej výstup presmerujte rúrou do `tail -n 10` (alebo podľa toho, koľko posledných krokov chcete uložiť).
3. výsledok presmerujte do súboru s názvom napríklad `figure-5.history`.

toto je lepšie ako zapisovanie si vecí do laboratórneho denníka,
pretože máte istotu, že vám nič neunikne.
zároveň to ukazuje hlavnú myšlienku shellu:
jednoduché nástroje, ktoré produkujú a spracúvajú riadky textu,
možno kombinovať mnohými spôsobmi
a riešiť tak širokú škálu problémov.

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
skopírujte súbory `seasonal/spring.csv` a `seasonal/summer.csv` do svojho domovského priečinka.

`@hint`
na kopírovanie použite `cp` a `~` ako skratku pre cestu k domovskému priečinku.

`@solution`
```{shell}
cp seasonal/s* ~

```

`@sct`
```{python}
msg="Použili ste príkaz `cp seasonal/s* ~` na skopírovanie potrebných súborov do vášho domovského adresára?"
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/spring.csv', missing_msg=msg).\
        has_code(r'2017-01-25,wisdom', incorrect_msg=msg),
    check_file('/home/repl/summer.csv', missing_msg=msg).\
        has_code(r'2017-01-11,canine', incorrect_msg=msg)
)
Ex().success_msg("Pozoruhodné vedenie záznamov! Ak ste pri zadávaní niektorých príkazov urobili preklep, môžete kedykoľvek použiť `nano` na vyčistenie súboru s históriou príkazov.")
```

***

```yaml
type: ConsoleExercise
key: 09a432e4df
xp: 35
```

`@instructions`
použite `grep` s príznakom `-h` (aby sa nevypisovali názvy súborov)
a `-v Tooth` (na výber riadkov, ktoré *nezodpovedajú* hlavičkovému riadku),
aby ste vybrali dátové záznamy zo súborov `spring.csv` a `summer.csv` v tomto poradí,
a výstup presmerujte do `temp.csv`.

`@hint`
príznaky uveďte pred názvami súborov.

`@solution`
```{shell}
grep -h -v Tooth spring.csv summer.csv > temp.csv

```

`@sct`
```{python}
msg1 = "Uistite sa, že presmerujete výstup príkazu `grep` do `temp.csv` pomocou `>`!"
msg2 = "Použili ste `grep -h -v ___ ___ ___` (doplňte medzery), aby ste naplnili `temp.csv`?"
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
presmerujte výstup `history` rúrou do `tail -n 3`
a výsledok presmerujte do `steps.txt`,
aby ste uložili posledné tri príkazy do súboru.
(musíte uložiť tri namiesto iba dvoch,
pretože samotný príkaz `history` bude tiež v zozname.)

`@hint`
nezabudnite, že presmerovanie pomocou `>` prichádza na koniec postupnosti príkazov spojených rúrou.

`@solution`
```{shell}
history | tail -n 3 > steps.txt

```

`@sct`
```{python}
msg1="Uistite sa, že presmerujete výstup vášho príkazu do súboru `steps.txt`."
msg2="Použili ste `history | tail ___ ___` (doplňte chýbajúce časti) na naplnenie súboru `steps.txt`?"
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
Ex().success_msg("Výborne! Poďme si to posunúť na vyššiu úroveň!")
```

---

## Ako môžem uložiť príkazy na neskoršie opätovné spustenie?

```yaml
type: BulletConsoleExercise
key: 4507a0dbd8
xp: 100
```

Doteraz ste shell používali interaktívne.
Keďže príkazy, ktoré zadávate, sú však len text,
môžete ich uložiť do súborov, aby ich shell mohol spúšťať znova a znova.
Ak chcete túto mocnú funkciu preskúmať,
vložte nasledujúci príkaz do súboru s názvom `headers.sh`:

```{shell}
head -n 1 seasonal/*.csv
```

Tento príkaz vyberie prvý riadok z každého súboru CSV v priečinku `seasonal`.
Keď tento súbor vytvoríte,
môžete ho spustiť zadaním:

```{shell}
bash headers.sh
```

Tým poviete shellu (čo je len program s názvom `bash`)
aby spustil príkazy obsiahnuté v súbore `headers.sh`,
čo vytvorí rovnaký výstup, ako keby ste príkazy spustili priamo.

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
Pomocou `nano dates.sh` vytvorte súbor s názvom `dates.sh`,
ktorý bude obsahovať tento príkaz:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

na extrahovanie prvého stĺpca zo všetkých súborov CSV v priečinku `seasonal`.

`@hint`
Vložte zobrazené príkazy do súboru bez ďalších prázdnych riadkov alebo medzier.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/dates.sh ~

```

`@sct`
```{python}
msg = "Zahrnuli ste riadok `cut -d , -f 1 seasonal/*.csv` do súboru `dates.sh`? Použite znova `nano dates.sh` na aktualizáciu súboru. Použite `Ctrl` + `O` na uloženie a `Ctrl` + `X` na ukončenie."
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
Pomocou `bash` spustite súbor `dates.sh`.

`@hint`
Na spustenie súboru použite `bash filename`.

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
      has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
      has_code("dates.sh", incorrect_msg = 'Zadali ste súbor `dates.sh`?')
    )
  )
)
```

---

## Ako môžem znova použiť rúry?

```yaml
type: BulletConsoleExercise
key: da13667750
xp: 100
```

Súbor plný príkazov shellu sa nazýva ***shell script**,
alebo skrátene len „skript".

Skripty nemusia mať názvy končiace na `.sh`,
ale táto lekcia bude používať túto konvenciu,
aby ste si ľahšie udržali prehľad, ktoré súbory sú skripty.

Skripty môžu obsahovať aj rúry.
Napríklad,
ak súbor `all-dates.sh` obsahuje tento riadok:

```{shell}
cut -d , -f 1 seasonal/*.csv | grep -v Date | sort | uniq
```

potom:

```{shell}
bash all-dates.sh > dates.out
```

extrahuje jedinečné dátumy zo sezónnych dátových súborov
a uloží ich do `dates.out`.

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
Vo vašom domovskom priečinku je pripravený súbor `teeth.sh`, ktorý obsahuje niekoľko prázdnych miest.
Pomocou editora Nano upravte súbor a nahraďte dva zástupné symboly `____`
reťazcami `seasonal/*.csv` a `-c`, aby tento skript vypísal počet výskytov
každého názvu zuba v CSV súboroch v priečinku `seasonal`.

`@hint`
Súbor upravte pomocou `nano teeth.sh`.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/teeth.sh ~

```

`@sct`
```{python}
msg="Nahradili ste prázdne miesta správne tak, aby príkaz v súbore `teeth.sh` znel `cut -d , -f 2 seasonal/*.csv | grep -v Tooth | sort | uniq -c`? Použite znova `nano teeth.sh`, aby ste vykonali potrebné zmeny."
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
Pomocou `bash` spustite `teeth.sh` a pomocou `>` presmerujte jeho výstup do `teeth.out`.

`@hint`
Nezabudnite, že `> teeth.out` musí byť *za* príkazom, ktorý generuje výstup.

`@solution`
```{shell}
# We need to use 'cp' below to satisfy our automated tests.
# You should only use the last line that runs 'bash'.
cp /solutions/teeth.sh .
bash teeth.sh > teeth.out

```

`@sct`
```{python}
msg="Presmerovali ste správne výsledok príkazu `bash teeth.sh` do `teeth.out` pomocou `>`?"
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    check_file('/home/repl/teeth.out').multi(
      has_code(r'31 canine', incorrect_msg=msg),
      has_code(r'17 wisdom', incorrect_msg=msg)
    ),
    multi(
      has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
      has_code("bash\s+teeth.sh", incorrect_msg = 'Spustili ste súbor `teeth.sh`?'),
      has_code(">\s+teeth.out", incorrect_msg = 'Presmerovali ste výstup do súboru `teeth.out`?')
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
Spustite `cat teeth.out` a skontrolujte výsledky.

`@hint`
Nezabudnite, že môžete napísať prvých pár znakov názvu súboru a potom stlačiť kláves Tab na automatické doplnenie.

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
      has_code("cat", incorrect_msg = 'Zavolali ste `cat`?'),
      has_code("teeth.out", incorrect_msg = 'Uviedli ste súbor `teeth.out`?')
    )
  )
)
Ex().success_msg("Výborne! Toto všetko môže na prvý pohľad pôsobiť trochu umelo, no dobrou správou je, že si krok po kroku automatizujete časti svojho pracovného postupu. To sa ako dátovému vedcovi určite zíde!")
```

---

## Ako môžem skriptom odovzdať názvy súborov?

```yaml
type: BulletConsoleExercise
key: c2623b9c14
xp: 100
```

Skript, ktorý spracúva konkrétne súbory, je užitočný ako záznam toho, čo ste urobili, ale ešte užitočnejší je skript, ktorý umožňuje spracovať ľubovoľné súbory.
Na tento účel môžete použiť špeciálny výraz `$@` (znak dolára, hneď za ktorým nasleduje znak zavináča),
ktorý znamená „všetky parametre príkazového riadka zadané skriptu".

Ak napríklad súbor `unique-lines.sh` obsahuje `sort $@ | uniq`, po spustení príkazu:

```{shell}
bash unique-lines.sh seasonal/summer.csv
```

shell nahradí `$@` za `seasonal/summer.csv` a spracuje jeden súbor. Ak spustíte:

```{shell}
bash unique-lines.sh seasonal/summer.csv seasonal/autumn.csv
```

spracuje dva dátové súbory, a tak ďalej.

_pripomíname, že ak chcete uložiť to, čo ste napísali v editore Nano, stlačte `Ctrl` + `O`, potom Enter na potvrdenie názvu súboru a nakoniec `Ctrl` + `X` na ukončenie editora._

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
Upravte skript `count-records.sh` pomocou editora Nano a doplňte dve zástupné miesta `____`
za `$@` a `-l` (_písmeno_), aby skript počítal počet riadkov v jednom alebo viacerých súboroch,
okrem prvého riadku každého z nich.

`@hint`
* Použite `nano count-records.sh` na úpravu súboru.
* Uistite sa, že zadávate _písmeno_ `-l`, a nie číslicu jeden.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/count-records.sh ~

```

`@sct`
```{python}
msg="Nahradili ste miesta na doplnenie správne tak, aby príkaz v súbore `count-records.sh` znel `tail -q -n +2 $@ | wc -l`? Použite znova `nano count-records.sh` na vykonanie potrebných zmien."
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
Spustite `count-records.sh` na `seasonal/*.csv`
a presmerujte výstup do `num-records.out` pomocou `>`.

`@hint`
Na presmerovanie výstupu použite `>`.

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
      has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
      has_code("bash\s+count-records.sh", incorrect_msg = 'Spustili ste súbor `count-records.sh`?'),
      has_code("seasonal/\*", incorrect_msg = 'Špecifikovali ste súbory na spracovanie pomocou `seasonal/*`?'),
      has_code(">\s+num-records.out", incorrect_msg = 'Presmerovali ste výstup do súboru `num-records.out`?')
    )
  )
)
Ex().success_msg("Výborná práca! Vaša sila v príkazovom riadku sa stále rozrastá!")
```

---

## Ako môžem spracovať jeden argument?

```yaml
type: PureMultipleChoiceExercise
key: 4092cb4cda
xp: 50
```

Okrem `$@`
vám shell umožňuje použiť aj `$1`, `$2` a tak ďalej na odkazovanie na konkrétne parametre príkazového riadka.
Vďaka tomu môžete písať príkazy, ktoré pôsobia jednoduchšie alebo prirodzenejšie než príkazy shellu.
Napríklad môžete vytvoriť skript s názvom `column.sh`, ktorý vyberie jeden stĺpec zo súboru CSV,
ak používateľ zadá názov súboru ako prvý parameter a stĺpec ako druhý:

```{shell}
cut -d , -f $2 $1
```

a potom ho spustíte takto:

```{shell}
bash column.sh seasonal/autumn.csv 1
```

Všimnite si, že skript používa oba parametre v opačnom poradí.

<hr>

Skript `get-field.sh` má prijať názov súboru,
číslo riadka, ktorý sa má vybrať,
číslo stĺpca, ktorý sa má vybrať,
a vypísať iba toto pole zo súboru CSV.
Napríklad:

```
bash get-field.sh seasonal/summer.csv 4 2
```

by malo vybrať druhé pole zo 4. riadka súboru `seasonal/summer.csv`.
Ktorý z nasledujúcich príkazov by sa mal vložiť do `get-field.sh`, aby sa to dosiahlo?

`@hint`
Nezabudnite, že parametre príkazového riadka sú číslované zľava doprava.

`@possible_answers`
- `head -n $1 $2 | tail -n 1 | cut -d , -f $3`
- [`head -n $2 $1 | tail -n 1 | cut -d , -f $3`]
- `head -n $3 $1 | tail -n 1 | cut -d , -f $2`
- `head -n $2 $3 | tail -n 1 | cut -d , -f $1`

`@feedback`
- Nie: tým by ste sa pokúsili použiť názov súboru ako počet riadkov, ktoré má vybrať príkaz `head`.
- Správne!
- Nie: tým by ste sa pokúsili použiť číslo stĺpca ako číslo riadka a naopak.
- Nie: tým by sa použilo číslo poľa ako názov súboru a naopak.

---

## Ako môže jeden shell skript robiť viacero vecí?

```yaml
type: TabConsoleExercise
key: 846bc70e9d
xp: 100
```

Naše shellové skripty doteraz obsahovali iba jeden príkaz alebo rúru, no skript môže obsahovať aj viacero riadkov príkazov. Môžete napríklad vytvoriť skript, ktorý vám povie, koľko záznamov má najkratší a najdlhší z vašich dátových súborov – teda rozsah dĺžok vašich množín dát.

V Nano sa „kopírovanie a vkladanie" robí tak, že prejdete na riadok, ktorý chcete skopírovať, stlačíte `CTRL` + `K` na jeho vystrihnutie a potom dvakrát `CTRL` + `U` na vloženie dvoch kópií.

_Pripomíname, že ak chcete uložiť to, čo ste napísali v Nano, stlačte `Ctrl` + `O` na zápis súboru, potom Enter na potvrdenie názvu súboru a napokon `Ctrl` + `X` na ukončenie editora._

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
V Nano upravte skript `range.sh`
a nahraďte oba zástupné znaky `____`
hodnotami `$@` a `-v`,
aby vypísal názvy a počet riadkov všetkých súborov zadaných v príkazovom riadku
*bez* zobrazenia celkového počtu riadkov vo všetkých súboroch.
(Neodčítavajte riadky so záhlavím stĺpcov zo súborov.)

`@hint`
Pomocou `wc -l $@` spočítate riadky vo všetkých súboroch zadaných v príkazovom riadku.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-1.sh range.sh

```

`@sct`
```{python}
msg="Nahradili ste prázdne miesta správne tak, aby príkaz v `range.sh` znel `wc -l $@ | grep -v total`? Použite znova `nano range.sh`, aby ste vykonali potrebné zmeny."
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
Znova v Nano pridajte `sort -n` a `head -n 1` v tomto poradí
do rúry v `range.sh`,
aby sa zobrazil názov a počet riadkov najkratšieho zo zadaných súborov.

`@hint`


`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-2.sh range.sh

```

`@sct`
```{python}
msg="Pridali ste `sort -n` a `head -n 1` spolu s rúrami do súboru `range.sh`? Opäť použite `nano range.sh`, aby ste vykonali potrebné zmeny."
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
Znova v Nano pridajte do `range.sh` druhý riadok, ktorý vypíše názov a počet záznamov
*najdlhšieho* súboru v priečinku *aj* najkratšieho.
Tento riadok by mal byť kópiou toho, ktorý ste už napísali,
no namiesto `sort -n` použite `sort -n -r`.

`@hint`
Skopírujte prvý riadok a upravte poradie triedenia.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-3.sh range.sh

```

`@sct`
```{python}
msg1="Ponechajte prvý riadok v súbore `range.sh`: `wc -l $@ | grep -v total | sort -n | head -n 1`"
msg2="Duplikovali ste prvý riadok v súbore `range.sh` a urobili ste v ňom malú zmenu? `sort -n -r` namiesto `sort -n`!"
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
Spustite skript na súboroch v priečinku `seasonal`
pomocou `seasonal/*.csv`, aby ste zachytili všetky súbory,
a presmerujte výstup pomocou `>`
do súboru s názvom `range.out` vo svojom domovskom priečinku.

`@hint`
Pomocou `bash range.sh` spustite svoj skript, pomocou `seasonal/*.csv` zadajte súbory a pomocou `> range.out` presmerujte výstup.

`@solution`
```{shell}
bash range.sh seasonal/*.csv > range.out

```

`@sct`
```{python}
msg="Presmerovali ste správne výstup príkazu `bash range.sh seasonal/*.csv` do súboru `range.out` pomocou `>`?"
Ex().multi(
has_cwd('/home/repl'),
multi(
has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
has_code("bash\s+range.sh", incorrect_msg = 'Spustili ste súbor `range.sh`?'),
has_code("seasonal/\*", incorrect_msg = 'Špecifikovali ste súbory na spracovanie pomocou `seasonal/*`?'),
has_code(">\s+range.out", incorrect_msg = 'Presmerovali ste výstup do súboru `range.out`?')
)
)

Ex().success_msg("Výborne. Prejdite na ďalšie cvičenie, kde sa naučíte písať slučky!")
```

---

## ako môžem písať cykly v shellovom skripte?

```yaml
type: BulletConsoleExercise
key: 6be8ca6009
xp: 100
```

shellové skripty môžu obsahovať aj cykly. Môžete ich zapísať pomocou bodkočiarok, alebo ich rozdeliť na riadky bez bodkočiarok, čo je prehľadnejšie:

```{shell}
# Print the first and last data records of each file.
for filename in $@
do
    head -n 2 $filename | tail -n 1
    tail -n 1 $filename
done
```

(príkazy vo vnútri cyklu nemusíte odsadzovať, ale vďaka odsadeniu je zápis prehľadnejší.)

prvý riadok tohto skriptu je **komentár**, ktorý čitateľovi hovorí, čo skript robí. komentáre začínajú znakom `#` a pokračujú až do konca riadka. vaše budúce ja vám poďakuje za stručné vysvetlenia, akým je toto, pridané ku každému skriptu, ktorý napíšete.

_pripomíname, že ak chcete uložiť napísané v editore nano, stlačte `Ctrl` + `O`, čím zapíšete súbor, potom Enter na potvrdenie názvu súboru a napokon `Ctrl` + `X` na ukončenie editora._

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
doplňte zástupné znaky v skripte `date-range.sh`
pomocou `$filename` (dvakrát), `head` a `tail`
tak, aby vypísal prvý a posledný dátum z jedného alebo viacerých súborov.

`@hint`
nezabudnite použiť `$filename` na získanie aktuálnej hodnoty premennej cyklu.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/date-range.sh date-range.sh

```

`@sct`
```{python}
msgpatt="V `date-range.sh` ste zmenili %s riadok v cykle tak, aby znel `%s`? Na vykonanie zmien použite `nano date-range.sh`."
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
spustite `date-range.sh` na všetkých štyroch sezónnych dátových súboroch
pomocou výrazu `seasonal/*.csv`, ktorý zodpovedá ich názvom.

`@hint`
výraz so zástupným znakom by mal začínať názvom priečinka.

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
      has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
      has_code("bash\s+date-range.sh", incorrect_msg = 'Spustili ste súbor `date-range.sh`?'),
      has_code("seasonal/\*", incorrect_msg = 'Špecifikovali ste súbory na spracovanie pomocou `seasonal/*`?')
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
spustite `date-range.sh` na všetkých štyroch sezónnych dátových súboroch pomocou výrazu `seasonal/*.csv`, ktorý zodpovedá ich názvom,
a presmerujte jeho výstup rúrou do `sort`, aby ste videli, že vaše skripty možno používať rovnako ako vstavané príkazy unixu.

`@hint`
použite rovnaký výraz so zástupným znakom, aký ste použili predtým.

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
      has_code("bash", incorrect_msg = 'Zavolali ste `bash`?'),
      has_code("bash\s+date-range.sh", incorrect_msg = 'Spustili ste súbor `date-range.sh`?'),
      has_code("seasonal/\*", incorrect_msg = 'Zadali ste súbory na spracovanie pomocou `seasonal/*`?'),
      has_code("|", incorrect_msg = 'Presmerovali ste výstup skriptu rúrou do `sort`?'),
      has_code("sort", incorrect_msg = 'Zavolali ste `sort`?')
    )
  )
)
Ex().success_msg("Magické! Všimnite si, aké kombinovateľné sú všetky veci, ktoré sme sa naučili.")
```

---

## čo sa stane, ak neuvediem názvy súborov?

```yaml
type: MultipleChoiceExercise
key: 8a162c4d54
xp: 50
```

bežnou chybou v shellových skriptoch (a interaktívnych príkazoch) je umiestniť názvy súborov na nesprávne miesto.
ak napíšete:

```{shell}
tail -n 3
```

príkaz `tail` nedostal žiadny názov súboru, a preto čaká na vstup z klávesnice.
to znamená, že ak napíšete:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

príkaz `tail` vypíše posledné tri riadky súboru `somefile.txt`,
ale `head` čaká donekonečna na vstup z klávesnice,
pretože nedostal názov súboru a pred ním v reťazci príkazov nič nie je.

<hr>

predstavte si, že ste omylom napísali:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

čo by ste mali urobiť ďalej?

`@possible_answers`
- počkať 10 sekúnd, kým `head` vyprší časový limit.
- napísať `somefile.txt` a stlačiť Enter, aby ste príkazu `head` poskytli nejaký vstup.
- použiť `Ctrl` + `C` na zastavenie bežiaceho programu `head`.

`@hint`
čo robí `head`, ak nedostane názov súboru a pred ním v reťazci príkazov nič nie je?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
a1 = 'Nie, príkazy nevyprší časový limit.'
a2 = 'Nie, tým sa príkazu `head` odovzdá text `somefile.txt` na spracovanie, no potom bude čakať na ďalší vstup.'
a3 = "Áno! Na zastavenie bežiaceho programu by ste mali použiť `Ctrl` + `C`. Týmto sa tento úvodný kurz končí! Ak máte záujem naučiť sa viac o nástrojoch príkazového riadka, vrelo odporúčame absolvovať náš bezplatný úvodný kurz do Gitu!"
Ex().has_chosen(3, [a1, a2, a3])
```
