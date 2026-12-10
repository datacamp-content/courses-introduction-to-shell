---
title: Kombinovanie nástrojov
description: >-
  Skutočná sila shellu Unix nespočíva v jednotlivých príkazoch, ale v tom, ako
  ľahko sa dajú kombinovať a vytvárať tak nové možnosti. Táto kapitola vám
  ukáže, ako túto silu využiť na výber požadovaných dát, a predstaví príkazy na
  triedenie hodnôt a odstraňovanie duplicít.
lessons:
  - nb_of_exercises: 12
    title: Ako môžem uložiť výstup príkazu do súboru?
---

## Ako môžem uložiť výstup príkazu do súboru?

```yaml
type: ConsoleExercise
key: 07a427d50c
xp: 100
```

Všetky nástroje, ktoré ste doteraz videli, umožňujú pomenovať vstupné súbory.
Väčšina z nich však nemá možnosť pomenovať výstupný súbor, pretože ho ani nepotrebuje.
Namiesto toho
môžete použiť **presmerovanie**, ktorým uložíte výstup ľubovoľného príkazu kamkoľvek chcete.
Ak spustíte tento príkaz:

```{shell}
head -n 5 seasonal/summer.csv
```

vypíše na obrazovku prvých 5 riadkov letných dát.
Ak namiesto toho spustíte tento príkaz:

```{shell}
head -n 5 seasonal/summer.csv > top.csv
```

na obrazovke sa nič nezobrazí.
Výstup príkazu `head` sa namiesto toho
uloží do nového súboru s názvom `top.csv`.
Obsah tohto súboru si môžete pozrieť pomocou `cat`:

```{shell}
cat top.csv
```

Znak väčšie ako `>` hovorí shellu, aby presmeroval výstup príkazu `head` do súboru.
Nie je súčasťou príkazu `head`;
namiesto toho
funguje s každým príkazom shellu, ktorý produkuje výstup.

`@instructions`
Skombinujte `tail` s presmerovaním a uložte posledných 5 riadkov súboru `seasonal/winter.csv` do súboru s názvom `last.csv`.

`@hint`
Použite `tail -n 5`, aby ste získali posledných 5 riadkov.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
tail -n 5 seasonal/winter.csv > last.csv
```

`@sct`
```{python}
patt = "Riadok `%s` by mal byť v súbore `last.csv`, ale nie je. Presmerujte výstup príkazu `tail -n 5 seasonal/winter.csv` do `last.csv` pomocou `>`."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/last.csv').multi(
        check_not(has_code('2017-07-01,incisor'), incorrect_msg='Súbor `last.csv` má príliš veľa riadkov. Použili ste príznak `-n 5` s príkazom `tail`?'),
        has_code('2017-07-17,canine', incorrect_msg=patt%'2017-07-17,canine'),
        has_code('2017-08-13,canine', incorrect_msg=patt%'2017-08-13,canine')
    )
)
Ex().success_msg("Výborne! Poďme si to precvičiť ešte trochu viac!")
```

---

## Ako môžem použiť výstup príkazu ako vstup?

```yaml
type: BulletConsoleExercise
key: f47d337593
xp: 100
```

Predstavme si, že chcete získať riadky zo stredu súboru.
Presnejšie povedané,
chcete získať riadky 3 až 5 z jedného z našich dátových súborov.
Môžete začať tak, že pomocou príkazu `head` získate prvých 5 riadkov
a presmerujete ich do súboru,
a potom pomocou `tail` vyberiete posledné 3:

```{shell}
head -n 5 seasonal/winter.csv > top.csv
tail -n 3 top.csv
```

Rýchla kontrola potvrdí, že ide o riadky 3 až 5 pôvodného súboru,
pretože sú to posledné 3 riadky z prvých 5.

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
Vyberte posledné dva riadky zo súboru `seasonal/winter.csv`
a uložte ich do súboru s názvom `bottom.csv`.

`@hint`
Na výber riadkov použite `tail` a na presmerovanie jeho výstupu znak `>`.

`@solution`
```{shell}
tail -n 2 seasonal/winter.csv > bottom.csv

```

`@sct`
```{python}
patt="Riadok `%s` by sa mal nachádzať v súbore `bottom.csv`, ale nie je tam. Presmerujte výstup príkazu `tail -n 2 seasonal/winter.csv` do súboru `bottom.csv` pomocou `>`."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').multi(
        check_not(has_code('2017-08-11,bicuspid'), incorrect_msg = '`bottom.csv` obsahuje príliš veľa riadkov. Použili ste príznak `-n 2` s príkazom `tail`?'),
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
Vyberte prvý riadok zo súboru `bottom.csv`,
aby ste získali predposledný riadok pôvodného súboru.

`@hint`
Na výber požadovaného riadku použite `head`.

`@solution`
```{shell}
head -n 1 bottom.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').has_code('2017-08-11,wisdom', incorrect_msg="Niečo nie je v poriadku so súborom `bottom.csv`. Uistite sa, že ste ho nezmenili!"),
    has_expr_output(strict=True, incorrect_msg="Použili ste príkaz `head` na súbore `bottom.csv` správne? Uistite sa, že ste správne použili prepínač `-n`.")
)

Ex().success_msg("Výborne. Prejdite na ďalšie cvičenie a zistite, ako kombinovať príkazy lepšími spôsobmi.")
```

---

## Ako lepšie kombinovať príkazy?

```yaml
type: ConsoleExercise
key: b36aea9a1e
xp: 100
```

Presmerovanie na kombinovanie príkazov má dve nevýhody:

1. Zanecháva množstvo pomocných súborov (napríklad `top.csv`).
2. Príkazy, ktorými získate konečný výsledok, sú rozptýlené vo viacerých riadkoch histórie.

Shell ponúka ďalší nástroj, ktorý rieši oba tieto problémy naraz — nazýva sa **rúra**.
Opäť začnite spustením príkazu `head`:

```{shell}
head -n 5 seasonal/summer.csv
```

Namiesto presmerovania výstupu príkazu `head` do súboru pridajte zvislú čiaru a príkaz `tail` *bez* názvu súboru:

```{shell}
head -n 5 seasonal/summer.csv | tail -n 3
```

Symbol rúry hovorí shellu, aby použil výstup príkazu naľavo ako vstup pre príkaz napravo.

`@instructions`
Pomocou príkazu `cut` vyberte všetky názvy zubov z 2. stĺpca súboru `seasonal/summer.csv` oddeleného čiarkami, potom výsledok presmerujte rúrou do príkazu `grep` s invertovanou zhodou, aby ste vylúčili hlavičkový riadok obsahujúci slovo „Tooth". *Príkazom `cut` a `grep` sme sa podrobne venovali v 2. kapitole, v cvičeniach 8 a 11.*

`@hint`
- Prvá časť príkazu má tvar `cut -d field_delimiter -f column_number filename`.
- Druhá časť príkazu má tvar `grep -v thing_to_match`.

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
    has_expr_output(incorrect_msg = 'Presmeroval(a) si výstup príkazu `cut -d , -f 2 seasonal/summer.csv` do `grep -v Tooth` pomocou `|`?'),
    check_not(has_output("Tooth"), incorrect_msg = 'Vylúčil(a) si riadok s hlavičkou `"Tooth"` pomocou `grep`?')
)
Ex().success_msg("Výborné prepojenie! Možno si teraz prvýkrát použil(a) `|`, ale určite to nebude naposledy!")
```

---

## Ako skombinovať viacero príkazov?

```yaml
type: ConsoleExercise
key: b8753881d6
xp: 100
```

Do reťazca môžete spojiť ľubovoľný počet príkazov.
Napríklad
tento príkaz:

```{shell}
cut -d , -f 1 seasonal/spring.csv | grep -v Date | head -n 10
```

urobí toto:

1. vyberie prvý stĺpec z jarných dát;
2. odstráni hlavičkový riadok obsahujúci slovo „Date"; a
3. vyberie prvých 10 riadkov skutočných dát.

`@instructions`
V predchádzajúcom cvičení ste použili tento príkaz na výber všetkých názvov zubov zo stĺpca 2 súboru `seasonal/summer.csv`:

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

Rozšírte tento reťazec príkazov o príkaz `head` tak, aby ste vybrali iba úplne prvý názov zuba.

`@hint`
Skopírujte a vložte kód z pokynov, pridajte rúru a potom zavolajte `head` s príznakom `-n`.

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
    has_output('^\s*canine\s*$', incorrect_msg = "Použili ste `|` na rozšírenie reťazca príkazov o príkaz `head`? Uistite sa, že ste správne nastavili príznak `-n`."),
    # by coincidence, tail -n 1 returns the same as head -n 1, so check that head was called
    has_code("head", "Použili ste `|` na rozšírenie reťazca príkazov o príkaz `head`?")
)
Ex().success_msg("Veselé reťazenie! Zreťazením niekoľkých príkazov môžete vytvárať výkonné dátové spracovateľské reťazce.")
```

---

## ako môžem spočítať záznamy v súbore?

```yaml
type: ConsoleExercise
key: ae6a48d6aa
xp: 100
```

príkaz `wc` (skratka pre „word count") vypíše počet **c**haracters (znakov), **w**ords (slov) a **l**ines (riadkov) v súbore.
Ak chcete, aby vypísal iba jednu z týchto hodnôt, použite `-c`, `-w` alebo `-l`.

`@instructions`
spočítajte, koľko záznamov v súbore `seasonal/spring.csv` má dátum v júli 2017 (`2017-07`).
- použite `grep` s čiastočným dátumom na výber riadkov a výsledok presmerujte rúrou do `wc` s príslušným príznakom na spočítanie riadkov.

`@hint`
- Pomocou `head seasonal/spring.csv` si pripomeňte formát dátumu.
- Prvá časť príkazu má tvar `grep text_na_vyhľadanie súbor`.
- Za rúrou `|` zavolajte `wc` s príznakom `-l`.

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
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("2017-07", incorrect_msg = "Hľadali ste `2017-07`?"),
      has_code("seasonal/spring.csv", incorrect_msg = "Hľadali ste v súbore `seasonal/spring.csv`?"),
      has_code("|", incorrect_msg = "Presmerovali ste výstup do `wc` pomocou `|`?"),      
      has_code("wc", incorrect_msg = "Zavolali ste `wc`?"),
      has_code("-l", incorrect_msg = "Počítali ste riadky pomocou `-l`?")
    )
  )
)
Ex().success_msg("Dôkladné počítanie! Zistenie, koľko dát máte k dispozícii, je skvelým prvým krokom pri každej analýze dát.")
```

---

## ako môžem naraz zadať viacero súborov?

```yaml
type: ConsoleExercise
key: 602d47e70c
xp: 100
```

väčšina príkazov shellu funguje na viacerých súboroch, ak im zadáte viacero názvov súborov.
napríklad takto môžete naraz získať prvý stĺpec zo všetkých súborov so sezónnymi dátami:

```{shell}
cut -d , -f 1 seasonal/winter.csv seasonal/spring.csv seasonal/summer.csv seasonal/autumn.csv
```

opakované vypisovanie názvov mnohých súborov je však zlý nápad:
zaberá to čas a skôr či neskôr niektorý súbor vynecháte alebo zopakujete jeho názov.
aby ste si uľahčili prácu,
shell vám umožňuje zadať zoznam súborov jediným výrazom pomocou **zástupných znakov**.
najbežnejším zástupným znakom je `*`,
ktorý znamená „zhoduj sa s nula alebo viacerými znakmi".
vďaka nemu môžeme vyššie uvedený príkaz `cut` skrátiť takto:

```{shell}
cut -d , -f 1 seasonal/*
```

alebo takto:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

`@instructions`
napíšte jeden príkaz s použitím `head`, ktorý získa prvé tri riadky zo súborov `seasonal/spring.csv` aj `seasonal/summer.csv`, spolu šesť riadkov dát, ale *nie* zo súborov s jesennými či zimnými dátami.
miesto vypisovania celých názvov súborov použite zástupný znak.

`@hint`
- príkaz má tvar `head -n počet_riadkov vzor_súborov`.
- súbory v priečinku `a`, ktoré sa začínajú na `b`, by ste mohli zapísať napríklad ako `a/b*`.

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
    has_expr_output(incorrect_msg = "Môžete použiť `seasonal/s*` na výber súborov `seasonal/spring.csv` a `seasonal/summer.csv`. Nezabudnite pomocou príznaku `-n` zahrnúť iba prvé tri riadky každého súboru!"),
    check_not(has_output('==> seasonal/autumn.csv <=='), incorrect_msg = "Nezahŕňajte výstup pre `seasonal/autumn.csv`. Môžete použiť `seasonal/s*` na výber súborov `seasonal/spring.csv` a `seasonal/summer.csv`"),
    check_not(has_output('==> seasonal/winter.csv <=='), incorrect_msg = "Nezahŕňajte výstup pre `seasonal/winter.csv`. Môžete použiť `seasonal/s*` na výber súborov `seasonal/spring.csv` a `seasonal/summer.csv`")
)
Ex().success_msg("Skvelá práca so zástupnými znakmi! Toto nadobúda ešte väčší význam, ak váš priečinok obsahuje stovky alebo tisíce súborov.")
```

---

## Aké ďalšie zástupné znaky môžem použiť?

```yaml
type: PureMultipleChoiceExercise
key: f8feeacd8c
xp: 50
```

Shell má aj ďalšie zástupné znaky,
hoci sa používajú menej často:

- `?` zodpovedá jednému znaku, takže `201?.txt` zodpovedá `2017.txt` alebo `2018.txt`, ale nie `2017-01.txt`.
- `[...]` zodpovedá ktorémukoľvek zo znakov v hranatých zátvorkách, takže `201[78].txt` zodpovedá `2017.txt` alebo `2018.txt`, ale nie `2016.txt`.
- `{...}` zodpovedá ktorémukoľvek zo vzorov oddelených čiarkou v zložených zátvorkách, takže `{*.txt, *.csv}` zodpovedá akémukoľvek súboru, ktorého názov končí na `.txt` alebo `.csv`, ale nie súborom, ktorých názov končí na `.pdf`.

<hr/>

Ktorý výraz by zodpovedal súborom `singh.pdf` a `johel.txt`, ale *nie* `sandhu.pdf` alebo `sandhu.txt`?

`@hint`
Postupne porovnajte každý výraz s každým názvom súboru.

`@possible_answers`
- `[sj]*.{.pdf, .txt}`
- `{s*.pdf, j*.txt}`
- `[singh,johel]{*.pdf, *.txt}`
- [`{singh.pdf, j*.txt}`]

`@feedback`
- Nesprávne: `.pdf` a `.txt` nie sú názvy súborov.
- Nesprávne: toto zodpovedá súboru `sandhu.pdf`.
- Nesprávne: výraz v hranatých zátvorkách zodpovedá iba jednému znaku, nie celým slovám.
- Správne!

---

## Ako môžem zoradiť riadky textu?

```yaml
type: ConsoleExercise
key: f06d9e310e
xp: 100
```

ako už názov napovedá,
`sort` radí dáta.
predvolene ich radí vzostupne v abecednom poradí,
ale pomocou príznakov `-n` a `-r` môžete radiť číselne, prípadne obrátiť poradie výstupu,
príznak `-b` zas hovorí príkazu, aby ignoroval úvodné medzery,
a `-f` ho inštruuje, aby **f**oldoval veľkosť písmen (teda nerozlišoval malé a veľké písmená).
v rúrach sa často najprv použije `grep` na odstránenie nežiaducich záznamov
a potom `sort` na zoradenie zvyšných záznamov.

`@instructions`
pamätáte si kombináciu `cut` a `grep` na výber všetkých názvov zubov zo stĺpca 2 súboru `seasonal/summer.csv`?

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

z tohto postupu vychádzajte a zoraďte názvy zubov v súbore `seasonal/winter.csv` (nie `summer.csv`) v zostupnom abecednom poradí. urobíte to tak, že rúru rozšírite o krok `sort`.

`@hint`
Skopírujte a vložte príkaz z pokynov, zmeňte názov súboru, pridajte rúru a zavolajte `sort` s príznakom `-r`.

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
      has_code("cut", incorrect_msg = "Zavolali ste `cut`?"),
      has_code("-d", incorrect_msg = "Zadali ste oddeľovač polí pomocou `-d`?"),
      has_code("seasonal/winter.csv", incorrect_msg = "Získali ste údaje zo súboru `seasonal/winter.csv`?"),
      has_code("|", incorrect_msg = "Presmerovali ste výstup z `cut` do `grep` a potom do `sort` pomocou `|`?"),      
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("-v", incorrect_msg = "Obrátili ste zhodu pomocou `-v`?"),
      has_code("Tooth", incorrect_msg = "Hľadali ste `Tooth`?"),
      has_code("sort", incorrect_msg = "Zavolali ste `sort`?"),
      has_code("-r", incorrect_msg = "Obrátili ste poradie zoradenia pomocou `-r`?")
    )
  )
)
Ex().success_msg("Zoradené! `sort` má mnoho využití. Napríklad presmerovaním `sort -n` do `head` zobrazíte najväčšie hodnoty.")
```

---

## Ako môžem odstrániť duplicitné riadky?

```yaml
type: ConsoleExercise
key: ed77aed337
xp: 100
```

Ďalší príkaz, ktorý sa často používa spolu s `sort`, je `uniq`,
ktorého úlohou je odstraňovať duplicitné riadky.
Presnejšie povedané,
odstraňuje *susediace* duplicitné riadky.
Ak súbor obsahuje:

```
2017-07-03
2017-07-03
2017-08-03
2017-08-03
```

príkaz `uniq` vytvorí:

```
2017-07-03
2017-08-03
```

ale ak obsahuje:

```
2017-07-03
2017-08-03
2017-07-03
2017-08-03
```

`uniq` vypíše všetky štyri riadky.
Dôvodom je, že `uniq` je navrhnutý tak, aby fungoval aj s veľmi veľkými súbormi.
Ak by mal odstraňovať nesusediace riadky zo súboru,
musel by si v pamäti uchovávať celý súbor
(alebo aspoň
všetky doteraz nájdené unikátne riadky).
Keďže odstraňuje len susediace duplicity,
stačí mu v pamäti uchovávať iba posledný unikátny riadok.

`@instructions`
Napíšte rúru, ktorá:

- získa druhý stĺpec zo súboru `seasonal/winter.csv`,
- odstráni z výstupu slovo „Tooth" tak, aby sa zobrazovali iba názvy zubov,
- zoradí výstup tak, aby všetky výskyty konkrétneho názvu zuba boli vedľa seba, a
- zobrazí každý názov zuba raz spolu s počtom jeho výskytov.

začiatok vašej rúry je rovnaký ako v predchádzajúcom cvičení:

```
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth
```

Rozšírte ho o príkaz `sort` a namiesto kombinácie `uniq` a `wc` použite `uniq -c`, aby ste zobrazili unikátne riadky spolu s počtom ich výskytov.

`@hint`
Skopírujte a vložte príkaz z pokynov, presmerujte ho cez rúru do `sort` bez prepínačov a potom opäť cez rúru do `uniq` s prepínačom `-c`.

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
                     incorrect_msg="Mali by ste začať týmto príkazom: `cut -d , -f 2 seasonal/winter.csv | grep -v Tooth`. Teraz ho rozšírte!"),
            has_code('\|\s+sort', incorrect_msg="Rozšírili ste príkaz o `| sort`?"),
            has_code('\|\s+uniq', incorrect_msg="Rozšírili ste príkaz o `| uniq`?"),
            has_code('-c', incorrect_msg="Zahrnuli ste počty pomocou `-c`?")
        )
    )
)
Ex().success_msg("Výborne! Po všetkej tejto práci s rúrou by bolo pekné, keby sme mohli výsledok uložiť, však?")
```

---

## Ako môžem uložiť výstup rúry?

```yaml
type: MultipleChoiceExercise
key: 4115aa25b2
xp: 50
```

Shell umožňuje presmerovať výstup postupnosti príkazov spojených rúrou:

```{shell}
cut -d , -f 2 seasonal/*.csv | grep -v Tooth > teeth-only.txt
```

Znak `>` sa však musí nachádzať na konci rúry:
ak sa ho pokúsime použiť uprostred, napríklad takto:

```{shell}
cut -d , -f 2 seasonal/*.csv > teeth-only.txt | grep -v Tooth
```

potom sa celý výstup príkazu `cut` zapíše do súboru `teeth-only.txt`,
takže pre `grep` nezostane nič
a ten navždy čaká na nejaký vstup.

<hr>

Čo sa stane, ak presmerovanie umiestnime na začiatok rúry, napríklad takto:

```{shell}
> result.txt head -n 3 seasonal/winter.csv
```

`@possible_answers`
- [Výstup príkazu sa presmeruje do súboru ako obvykle.]
- Shell to nahlási ako chybu.
- Shell navždy čaká na vstup.

`@hint`
Vyskúšajte si to v shelli.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(1, ['Správne!', 'Nie; shell to v skutočnosti dokáže vykonať.', 'Nie; shell to v skutočnosti dokáže vykonať.'])
```

---

## ako zastaviť bežiaci program?

```yaml
type: ConsoleExercise
key: d1694dbdcd
xp: 100
```

Príkazy a skripty, ktoré ste doteraz spúšťali, sa vykonali rýchlo,
ale niektoré úlohy trvajú minúty, hodiny či dokonca dni.
Môže sa tiež stať, že omylom umiestnite presmerovanie doprostred rúry,
čím sa program zasekne.
Ak sa rozhodnete, že nechcete, aby program ďalej bežal,
stlačením `Ctrl` + `C` ho ukončíte.
V dokumentácii Unixu sa to často zapisuje ako `^C`;
pričom „c" môže byť aj malé.

`@instructions`
Spustite príkaz:

```{shell}
head
```

bez argumentov (takže bude čakať na vstup, ktorý nikdy nepríde)
a potom ho zastavte stlačením `Ctrl` + `C`.

`@hint`
Jednoducho napíšte head, stlačte Enter a bežiaci program ukončite kombináciou `Ctrl` + `C`.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
# Simply type head, hit Enter and exit the running program with `Ctrl` + `C`.
```

`@sct`
```{python}
Ex().has_code(r'\s*head\s*', fixed=False, incorrect_msg="Použili ste `head`?")
```

---

## Na záver

```yaml
type: BulletConsoleExercise
key: 659d3caa48
xp: 100
```

Na záver zostavíte pipeline, pomocou ktorej zistíte, koľko záznamov obsahuje najkratší zo súborov so sezónnymi dátami.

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
Pomocou príkazu `wc` s príslušnými parametrami zobrazte počet riadkov vo všetkých súboroch so sezónnymi dátami.
(Namiesto zadávania všetkých názvov súborov ručne použite zástupný znak.)

`@hint`
Pomocou `-l` zobrazíte iba počet riadkov a pomocou `*` priradíte názvy súborov.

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
      has_code("wc", incorrect_msg = "Zavolali ste `wc`?"),
      has_code("-l", incorrect_msg = "Spočítali ste počet riadkov pomocou `-l`?"),
      has_code("seasonal/\*", incorrect_msg = "Získali ste údaje zo všetkých súborov `seasonal/*`?")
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
K predchádzajúcemu príkazu pridajte pomocou rúry ďalší príkaz, ktorý odstráni riadok obsahujúci slovo „total".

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
      has_code("wc", incorrect_msg = "Zavolali ste `wc`?"),
      has_code("-l", incorrect_msg = "Spočítali ste počet riadkov pomocou `-l`?"),
      has_code("seasonal/\*", incorrect_msg = "Získali ste údaje zo všetkých súborov `seasonal/*`?"),
      has_code("|", incorrect_msg = "Presmerovali ste výstup z `wc` do `grep` pomocou `|`?"),      
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("-v", incorrect_msg = "Invertovali ste zhodu pomocou `-v`?"),
      has_code("total", incorrect_msg = "Hľadali ste `total`?")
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
Pridajte do pipeline ďalšie dve fázy, ktoré pomocou `sort -n` a `head -n 1` nájdu súbor s najmenším počtom riadkov.

`@hint`
- Pomocou prepínača `-n` príkazu `sort` zoradíte hodnoty numericky.
- Pomocou prepínača `-n` príkazu `head` obmedzíte výstup na 1 riadok.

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
      has_code("wc", incorrect_msg = "Zavolali ste `wc`?"),
      has_code("-l", incorrect_msg = "Spočítali ste počet riadkov pomocou `-l`?"),
      has_code("seasonal/\*", incorrect_msg = "Získali ste údaje zo všetkých súborov `seasonal/*`?"),
      has_code("|", incorrect_msg = "Presmerovali ste výstup z `wc` do `grep`, potom do `sort` a nakoniec do `head` pomocou `|`?"),      
      has_code("grep", incorrect_msg = "Zavolali ste `grep`?"),
      has_code("-v", incorrect_msg = "Invertovali ste zhodu pomocou `-v`?"),
      has_code("total", incorrect_msg = "Vyhľadali ste `total`?"),
      has_code("sort", incorrect_msg = "Zavolali ste `sort`?"),
      has_code("-n", incorrect_msg = "Zadali ste počet riadkov, ktoré sa majú ponechať, pomocou `-n`?"),
      has_code("1", incorrect_msg = "Zadali ste 1 riadok, ktorý sa má ponechať, pomocou `-n 1`?")
    )
  )
)
Ex().success_msg("Výborne! Ukazuje sa, že `autumn.csv` je súbor s najmenším počtom riadkov. Poďte sa v 4. kapitole dozvedieť viac o dávkovom spracovaní!")
```
