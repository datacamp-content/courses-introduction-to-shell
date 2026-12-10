---
title: Práca so súbormi a priečinkami
description: >-
  Táto kapitola je stručným úvodom do shellu Unix. Dozviete sa, prečo sa používa
  aj po takmer 50 rokoch, ako sa líši od grafických nástrojov, ktoré možno
  poznáte lepšie, ako sa v shelli pohybovať a ako vytvárať, upravovať a mazať
  súbory a priečinky.
free_preview: true
lessons:
  - nb_of_exercises: 12
    title: Ako sa shell porovnáva s grafickým rozhraním?
---

## ako sa shell porovnáva s grafickým rozhraním počítača?

```yaml
type: PureMultipleChoiceExercise
key: badd717ea4
xp: 50
```

Operačný systém ako Windows, Linux alebo Mac OS je špeciálny druh programu.
Riadi procesor počítača, pevný disk a sieťové pripojenie,
ale jeho najdôležitejšou úlohou je spúšťať iné programy.

Keďže ľudia nie sú digitálni,
potrebujú na komunikáciu s operačným systémom nejaké rozhranie.
Najbežnejším je dnes grafický správca súborov,
ktorý prekladá kliknutia a dvojkliky na príkazy na otváranie súborov a spúšťanie programov.
Predtým, ako mali počítače grafické displeje,
však ľudia zadávali pokyny do programu nazývaného **príkazový shell**.
Zakaždým, keď zadáte príkaz,
shell spustí nejaké ďalšie programy,
vypíše ich výstup v ľudsky čitateľnej podobe
a potom zobrazí *výzvu*, ktorá signalizuje, že je pripravený prijať ďalší príkaz.
(Jeho názov vychádza z myšlienky, že ide o „vonkajší obal" počítača.)

Zadávanie príkazov namiesto klikania a ťahania môže spočiatku pôsobiť nešikovne,
ale ako uvidíte,
akonáhle začnete počítaču presne hovoriť, čo má robiť,
môžete kombinovať staré príkazy a vytvárať z nich nové
a automatizovať opakujúce sa operácie
iba pomocou niekoľkých stlačení klávesov.

<hr>
Aký je vzťah medzi grafickým správcom súborov, ktorý väčšina ľudí používa, a príkazovým shellom?

`@hint`
nezabudnite, že používateľ môže s operačným systémom komunikovať iba prostredníctvom nejakého programu.

`@possible_answers`
- správca súborov umožňuje zobrazovať a upravovať súbory, zatiaľ čo shell umožňuje spúšťať programy.
- správca súborov je postavený na shelle.
- shell je súčasťou operačného systému, zatiaľ čo správca súborov je samostatný.
- [oba sú rozhrania na zadávanie príkazov operačnému systému.]

`@feedback`
- oba umožňujú zobrazovať a upravovať súbory a spúšťať programy.
- grafické správcovia súborov aj shell volajú tie isté základné funkcie operačného systému.
- shell aj správca súborov sú programy, ktoré prekladajú príkazy používateľa (napísané alebo kliknuté) na volania operačného systému.
- správne! oba zoberú príkazy používateľa (napísané alebo kliknuté) a odošlú ich operačnému systému.

---

## Kde sa nachádzam?

```yaml
type: MultipleChoiceExercise
key: 7c1481dbd3
xp: 50
```

**Súborový systém** spravuje súbory a adresáre (alebo priečinky).
Každý z nich je identifikovaný **absolútnou cestou**,
ktorá ukazuje, ako sa k nemu dostať z **koreňového adresára** súborového systému:
`/home/repl` je adresár `repl` v adresári `home`,
`/home/repl/course.txt` je súbor `course.txt` v tomto adresári
a samotné `/` je koreňový adresár.

Ak chcete zistiť, kde sa práve nachádzate v súborovom systéme,
spustite príkaz `pwd`
(skratka z „**p**rint **w**orking **d**irectory").
Tento príkaz vypíše absolútnu cestu vášho **aktuálneho pracovného adresára**,
teda miesta, kde shell štandardne spúšťa príkazy a hľadá súbory.

<hr>
Spustite `pwd`.
Kde sa práve nachádzate?

`@possible_answers`
- `/home`
- `/repl`
- `/home/repl`

`@hint`
Unixové systémy zvyčajne umiestňujú domovské priečinky všetkých používateľov do adresára `/home`.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "That is not the correct path."
correct = "Correct - you are in `/home/repl`."

Ex().has_chosen(3, [err, err, correct])
```

---

## Ako môžem identifikovať súbory a priečinky?

```yaml
type: MultipleChoiceExercise
key: f5b0499835
xp: 50
```

`pwd` vám povie, kde sa nachádzate.
Ak chcete zistiť, čo sa tam nachádza,
zadajte `ls` (skratka anglického slova „**l**i**s**ting", čiže výpis) a stlačte kláves enter.
Samotný príkaz
`ls` vypíše obsah aktuálneho priečinka
(toho, ktorý zobrazuje `pwd`).
Ak pridáte názvy niektorých súborov,
`ls` ich vypíše,
a ak pridáte názvy priečinkov,
vypíše ich obsah.
Napríklad
`ls /home/repl` zobrazí obsah vášho úvodného priečinka
(zvyčajne nazývaného **domovský priečinok**).

<hr>
Použite `ls` so správnym argumentom, aby ste vypísali súbory v priečinku `/home/repl/seasonal`
(ktorý obsahuje informácie o zubných zákrokoch podľa dátumu, rozdelené podľa ročných období).
Ktorý z týchto súborov sa *nenachádza* v danom priečinku?

`@possible_answers`
- `autumn.csv`
- `fall.csv`
- `spring.csv`
- `winter.csv`

`@hint`
Ak príkazu `ls` zadáte cestu, zobrazí, čo sa v nej nachádza.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "Tento súbor sa nachádza v priečinku `seasonal`."
correct = "Správne - tento súbor sa *nenachádza* v priečinku `seasonal`."

Ex().has_chosen(2, [err, correct, err, err])
```

---

## ako inak môžem identifikovať súbory a priečinky?

```yaml
type: BulletConsoleExercise
key: a766184b59
xp: 100
```

absolútna cesta je ako zemepisná šírka a dĺžka: má rovnakú hodnotu bez ohľadu na to, kde sa nachádzate. **relatívna cesta** naproti tomu určuje umiestnenie vzhľadom na to, kde práve ste: je to ako povedať „20 kilometrov na sever".

príklady:
- ak sa nachádzate v priečinku `/home/repl`, **relatívna** cesta `seasonal` určuje ten istý priečinok ako **absolútna** cesta `/home/repl/seasonal`. 
- ak sa nachádzate v priečinku `/home/repl/seasonal`, **relatívna** cesta `winter.csv` určuje ten istý súbor ako **absolútna** cesta `/home/repl/seasonal/winter.csv`.

shell určuje, či je cesta absolútna alebo relatívna, podľa jej prvého znaku: ak začína znakom `/`, je absolútna. ak *nezačína* znakom `/`, je relatívna.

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
nachádzate sa v `/home/repl`. pomocou príkazu `ls` a **relatívnej cesty** vypíšte súbor, ktorého absolútna cesta je `/home/repl/course.txt` (a iba tento súbor).

`@hint`
relatívnu cestu k súboru alebo priečinku pod vaším aktuálnym umiestnením väčšinou zostavíte tak,
že od absolútnej cesty k požadovanému objektu
odpočítate absolútnu cestu vášho aktuálneho umiestnenia.

`@solution`
```{shell}
ls course.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nezavolali ste `ls` na vygenerovanie výpisu súborov."), # to prevent `echo "course.txt"`
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +course.txt", incorrect_msg = "Váš príkaz nevygeneroval správny výpis súborov. Použite `ls` nasledované relatívnou cestou k `/home/repl/course.txt`.")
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
nachádzate sa v `/home/repl`.
pomocou príkazu `ls` a **relatívnej** cesty
vypíšte súbor `/home/repl/seasonal/summer.csv` (a iba tento súbor).

`@hint`
relatívne cesty *nezačínajú* lomkou „/".

`@solution`
```{shell}
ls seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nezavolali ste `ls` na vygenerovanie zoznamu súborov."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +seasonal/summer.csv", incorrect_msg = "Váš príkaz nevygeneroval správny zoznam súborov. Použite `ls` nasledovaný relatívnou cestou k `/home/repl/seasonal/summer.csv`.")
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
nachádzate sa v `/home/repl`.
pomocou príkazu `ls` a **relatívnej** cesty
vypíšte obsah priečinka `/home/repl/people`.

`@hint`
relatívne cesty nezačínajú lomkou „/".

`@solution`
```{shell}
ls people

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "Nezavolali ste príkaz `ls` na vygenerovanie zoznamu súborov."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +people", incorrect_msg = "Váš príkaz nevygeneroval správny zoznam súborov. Použite `ls` nasledovaný relatívnou cestou k `/home/repl/people`.")
    )
)
Ex().success_msg("Výborne. Teraz, keď viete, ako vypísať súbory a adresáre, pozrime sa, ako sa môžete pohybovať po súborovom systéme!")
```

---

## Ako sa môžem presunúť do iného priečinka?

```yaml
type: BulletConsoleExercise
key: dbdaec5610
xp: 100
```

Podobne ako sa môžete pohybovať v prehliadači súborov dvojitým kliknutím na priečinky,
môžete sa pohybovať v súborovom systéme pomocou príkazu `cd`
(skratka z anglického „change directory", čiže zmena priečinka).

Ak zadáte `cd seasonal` a potom `pwd`,
shell vám oznámi, že sa teraz nachádzate v `/home/repl/seasonal`.
Ak potom spustíte samotný príkaz `ls`,
zobrazí sa vám obsah priečinka `/home/repl/seasonal`,
pretože práve tam sa nachádzate.
Ak sa chcete vrátiť do svojho domovského priečinka `/home/repl`,
môžete použiť príkaz `cd /home/repl`.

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
Nachádzate sa v `/home/repl`/.
Zmeňte priečinok na `/home/repl/seasonal` pomocou relatívnej cesty.

`@hint`
Nezabudnite, že `cd` je skratka z anglického „change directory" (zmena priečinka) a že relatívne cesty nezačínajú lomkou „/".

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
key: e69c8eac15
xp: 35
```

`@instructions`
Pomocou `pwd` skontrolujte, že ste tam.

`@hint`
Nezabudnite po zadaní príkazu stlačiť kláves „enter" alebo „return".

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
Pomocou `ls` bez zadania cesty zistite, čo sa nachádza v tomto priečinku.

`@hint`
Nezabudnite po príkaze stlačiť kláves „enter" alebo „return".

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
      has_code('ls', incorrect_msg="Váš príkaz nevygeneroval správny výstup. Použili ste príkaz `ls` bez ciest na zobrazenie obsahu aktuálneho adresára?")
    )
)

Ex().success_msg("Výborne! Toto bolo o presúvaní sa do podadresárov. A čo presúvanie sa vyššie? Poďme na to!")
```

---

## Ako sa môžem presunúť o priečinok vyššie?

```yaml
type: PureMultipleChoiceExercise
key: 09c717ef76
xp: 50
```

**Nadradený priečinok** (parent) priečinka je priečinok, ktorý sa nachádza o úroveň vyššie.
Napríklad `/home` je nadradeným priečinkom `/home/repl`,
a `/home/repl` je nadradeným priečinkom `/home/repl/seasonal`.
Absolútnu cestu k nadradenému priečinku môžete vždy zadať príkazom ako `cd` alebo `ls`.
Častejšie sa však oplatí využiť špeciálnu cestu `..`
(dve bodky bez medzery), ktorá znamená „priečinok o úroveň vyššie, než v ktorom sa práve nachádzam".
Ak ste v `/home/repl/seasonal`,
príkaz `cd ..` vás presunie o úroveň vyššie do `/home/repl`.
Ak použijete `cd ..` ešte raz,
ocitnete sa v `/home`.
Ďalší príkaz `cd ..` vás presunie do *koreňového priečinka* `/`,
ktorý je úplne na vrchole súborového systému.
(Nezabudnite dať medzeru medzi `cd` a `..` - ide o príkaz a cestu, nie o jediný štvorpísmenový príkaz.)

Samostatná bodka, `.`, vždy znamená „aktuálny priečinok",
takže samostatné `ls` a `ls .` robia to isté,
zatiaľ čo `cd .` nemá žiadny účinok
(pretože vás presunie do priečinka, v ktorom sa už nachádzate).

Poslednou špeciálnou cestou je `~` (znak vlnovky),
ktorý znamená „váš domovský priečinok",
napríklad `/home/repl`.
Nech ste kdekoľvek,
`ls ~` vždy vypíše obsah vášho domovského priečinka
a `cd ~` vás vždy prenesie domov.

<hr>
Ak ste v `/home/repl/seasonal`,
kam vás presunie príkaz `cd ~/../.`?

`@hint`
Prejdite cestu priečinok po priečinku.

`@possible_answers`
- `/home/repl`
- [`/home`]
- `/home/repl/seasonal`
- `/` (koreňový priečinok)

`@feedback`
- Nie, ale tam by vás dostalo samostatné `~` alebo `..`.
- Správne! Táto cesta znamená „domovský priečinok", „o úroveň vyššie", „tu".
- Nie, ale to by urobilo samostatné `.`.
- Nie, posledná časť cesty je `.` (čo znamená „tu"), nie `..` (čo znamená „vyššie").

---

## ako môžem kopírovať súbory?

```yaml
type: BulletConsoleExercise
key: 832de9e74c
xp: 100
```

často budete chcieť súbory kopírovať,
presúvať ich do iných priečinkov, aby ste si ich usporiadali,
alebo ich premenovávať.
Jeden z príkazov, ktorý to umožňuje, je `cp` — skratka pre „copy" (kopírovať).
ak `original.txt` je existujúci súbor, potom:

```{shell}
cp original.txt duplicate.txt
```

vytvorí kópiu súboru `original.txt` s názvom `duplicate.txt`.
ak už súbor s názvom `duplicate.txt` existoval,
bude prepísaný.
ak je posledným parametrom príkazu `cp` existujúci priečinok,
potom príkaz ako:

```{shell}
cp seasonal/autumn.csv seasonal/winter.csv backup
```

skopíruje *všetky* súbory do tohto priečinka.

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
vytvorte kópiu súboru `seasonal/summer.csv` v priečinku `backup` (ktorý sa tiež nachádza v `/home/repl`)
a nový súbor pomenujte `summer.bck`.

`@hint`
spojte názov cieľového priečinka s názvom kopírovaného súboru,
čím vytvoríte relatívnu cestu pre nový súbor.

`@solution`
```{shell}
cp seasonal/summer.csv backup/summer.bck

```

`@sct`
```{python}
Ex().check_correct(
    check_file('/home/repl/backup/summer.bck', missing_msg="Zdá sa, že súbor `summer.bck` neexistuje v adresári `backup`. Zadajte príkazu `cp` dve cesty: existujúci súbor (`seasonal/summer.csv`) a cieľový súbor (`backup/summer.bck`)."),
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
skopírujte súbory `spring.csv` a `summer.csv` z priečinka `seasonal` do priečinka `backup`,
*bez* zmeny aktuálneho pracovného priečinka (`/home/repl`).

`@hint`
použite `cp` s názvami súborov, ktoré chcete skopírovať,
a *potom* s názvom priečinka, do ktorého sa majú skopírovať.

`@solution`
```{shell}
cp seasonal/spring.csv seasonal/summer.csv backup

```

`@sct`
```{python}
patt = "Zdá sa, že súbor `%s` nebol skopírovaný do adresára `backup`. Príkazu `cp` poskytnite dva názvy súborov a názov adresára."
Ex().multi(
    has_cwd('/home/repl', incorrect_msg="Uistite sa, že súbory kopírujete, keď sa nachádzate v `{{dir}}`! Použite `cd {{dir}}` na návrat tam."),
    check_file('/home/repl/backup/spring.csv', missing_msg=patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=patt%'summer.csv')
)
Ex().success_msg("Výborne. Okrem kopírovania by sme mali byť schopní aj presúvať súbory z jedného adresára do druhého. Naučte sa to v nasledujúcom cvičení!")
```

---

## ako môžem presunúť súbor?

```yaml
type: ConsoleExercise
key: 663a083a3c
xp: 100
```

zatiaľ čo `cp` súbor kopíruje,
`mv` ho presúva z jedného priečinka do druhého,
podobne ako keby ste ho presunuli v grafickom prehliadači súborov.
parametre spracúva rovnako ako `cp`,
takže príkaz:

```{shell}
mv autumn.csv winter.csv ..
```

presunie súbory `autumn.csv` a `winter.csv` z aktuálneho pracovného priečinka
o úroveň vyššie, do jeho nadradeného priečinka
(pretože `..` vždy odkazuje na priečinok nad vašou aktuálnou polohou).

`@instructions`
nachádzate sa v `/home/repl`, ktorý obsahuje podpriečinky `seasonal` a `backup`.
pomocou jedného príkazu presuňte `spring.csv` a `summer.csv` z priečinka `seasonal` do priečinka `backup`.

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
backup_patt="Súbor `%s` sa nenachádza v adresári `backup`. Použili ste príkaz `mv` správne? Ako parametre pre `mv` použite dva názvy súborov a adresár."
seasonal_patt="Súbor `%s` sa stále nachádza v adresári `seasonal`. Uistite sa, že súbory presúvate pomocou `mv` a nie kopírujete pomocou `cp`!"
Ex().multi(
    check_file('/home/repl/backup/spring.csv', missing_msg=backup_patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=backup_patt%'summer.csv'),
    check_not(check_file('/home/repl/seasonal/spring.csv'), incorrect_msg=seasonal_patt%'spring.csv'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg=seasonal_patt%'summer.csv')
)
Ex().success_msg("Výborne, poďme pokračovať v tejto jazde shellom!")
```

---

## ako môžem premenovať súbory?

```yaml
type: BulletConsoleExercise
key: 001801a652
xp: 100
```

príkaz `mv` sa dá použiť aj na premenovanie súborov. ak spustíte:

```{shell}
mv course.txt old-course.txt
```

súbor `course.txt` v aktuálnom pracovnom priečinku sa „presunie" do súboru `old-course.txt`.
je to iné, ako fungujú bežné prehliadače súborov,
ale často sa to hodí.

pozor:
rovnako ako `cp`,
aj `mv` prepíše existujúce súbory.
ak by ste,
napríklad,
už mali súbor s názvom `old-course.txt`,
vyššie uvedený príkaz by ho nahradil obsahom súboru `course.txt`.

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
prejdite do priečinka `seasonal`.

`@hint`
nezabudnite, že `cd` znamená „change directory" (zmeniť priečinok) a relatívne cesty nezačínajú lomkou „/".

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
key: ed5fe1df23
xp: 35
```

`@instructions`
premenujte súbor `winter.csv` na `winter.csv.bck`.

`@hint`
použite `mv` s aktuálnym názvom súboru a názvom, aký mu chcete dať, v tomto poradí.

`@solution`
```{shell}
mv winter.csv winter.csv.bck

```

`@sct`
```{python}
hint = " Použite `mv` s dvoma argumentmi: súbor, ktorý chcete premenovať (`winter.csv`), a nový názov súboru (`winter.csv.bck`)."
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    multi(
        check_file('/home/repl/seasonal/winter.csv.bck', missing_msg="Očakávali sme, že v adresári nájdeme `winter.csv.bck`." + hint),
        check_not(check_file('/home/repl/seasonal/winter.csv'), incorrect_msg="Už sme neočakávali, že `winter.csv` bude stále v adresári." + hint)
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
spustite `ls` a skontrolujte, či všetko prebehlo správne.

`@hint`
nezabudnite stlačiť „enter" alebo „return", aby sa príkaz spustil.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    has_expr_output(incorrect_msg="Použili ste príkaz `ls` na vypísanie obsahu vášho aktuálneho pracovného adresára?")
)
Ex().multi(
    has_cwd("/home/repl/seasonal"),
    check_correct(
      has_expr_output(strict=True),
      has_code("ls", incorrect_msg = "Váš príkaz nevygeneroval správny výpis súborov. Použite `ls` bez argumentov na vypísanie obsahu vášho aktuálneho pracovného adresára.")
    )
)
Ex().success_msg("Kopírovanie, presúvanie, premenovávanie – všetko ste zvládli! Ďalej nás čaká mazanie súborov.")
```

---

## Ako môžem odstrániť súbory?

```yaml
type: BulletConsoleExercise
key: '2734680614'
xp: 100
```

Súbory môžeme kopírovať a presúvať;
na ich odstránenie
používame `rm`,
čo znamená „remove" (odstrániť).
Podobne ako pri `cp` a `mv`
môžete príkazu `rm` zadať názvy toľkých súborov, koľko chcete, napríklad:

```{shell}
rm thesis.txt backup/thesis-2017-08.txt
```

odstráni súbory `thesis.txt` aj `backup/thesis-2017-08.txt`

`rm` robí presne to, čo hovorí jeho názov,
a robí to okamžite:
na rozdiel od grafických správcov súborov
shell nemá kôš,
takže keď zadáte príkaz vyššie,
vaša práca je nenávratne preč.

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
Nachádzate sa v `/home/repl`.
Prejdite do priečinka `seasonal`.

`@hint`
Pamätajte, že `cd` znamená „change directory" (zmeniť priečinok) a že relatívna cesta nezačína lomkou „/".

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
Odstráňte `autumn.csv`.

`@hint`
Pamätajte, že `rm` znamená „remove" (odstrániť).

`@solution`
```{shell}
rm autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_not(check_file('/home/repl/seasonal/autumn.csv'), incorrect_msg="Neočakávali sme, že súbor `autumn.csv` bude stále v adresári `seasonal`. Použite `rm` s cestou k súboru, ktorý chcete odstrániť."),
    has_code('rm', incorrect_msg = 'Na odstránenie súboru použite `rm`, namiesto jeho presúvania.')
)
```

***

```yaml
type: ConsoleExercise
key: 09f2d105cd
xp: 25
```

`@instructions`
Vráťte sa do svojho domovského priečinka.

`@hint`
Ak použijete `cd` bez zadania cesty, presunie vás do domovského priečinka.

`@solution`
```{shell}
cd

```

`@sct`
```{python}
Ex().has_cwd('/home/repl', incorrect_msg="Použite `cd ..` alebo `cd ~` na návrat do domovského adresára.")
```

***

```yaml
type: ConsoleExercise
key: 9eaf49744c
xp: 25
```

`@instructions`
Odstráňte `seasonal/summer.csv` bez toho, aby ste znova menili priečinok.

`@hint`
Pamätajte, že `rm` znamená „remove" (odstrániť).

`@solution`
```{shell}
rm seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg="Neočakávali sme, že súbor `summer.csv` bude stále v adresári `seasonal`. Použite `rm` s cestou k súboru, ktorý chcete odstrániť."),
    has_code('rm', incorrect_msg = 'Na odstránenie súboru použite `rm`, namiesto jeho presúvania.')
)
Ex().success_msg("Pôsobivé! Poďme na ďalší!")
```

---

## ako môžem vytvárať a mazať priečinky?

```yaml
type: BulletConsoleExercise
key: 63e8fbd0c2
xp: 100
```

`mv` zaobchádza s priečinkami rovnako ako so súbormi:
ak sa nachádzate vo svojom domovskom priečinku a spustíte `mv seasonal by-season`,
`mv` zmení názov priečinka `seasonal` na `by-season`.
`rm` však funguje inak.

ak sa pokúsite príkazom `rm` zmazať priečinok,
shell vypíše chybové hlásenie, že to nie je možné —
predovšetkým preto, aby ste si náhodou nevymazali celý priečinok plný práce.
miesto toho
môžete použiť samostatný príkaz `rmdir`.
pre väčšiu bezpečnosť
funguje iba vtedy, keď je priečinok prázdny,	akže súbory v priečinku musíte zmazať *pred* tým, ako zmažete samotný priečinok.
(skúsení používatelia môžu na rovnaký účel použiť `rm` s voľbou `-r`;
o voľbách príkazov sa budeme baviť v nasledujúcej kapitole.)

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
bez zmeny priečinka
zmažte súbor `agarwal.txt` v priečinku `people`.

`@hint`
nezabudnite, že `rm` znamená „remove" (odstrániť) a že relatívna cesta nezačína lomkou „/".

`@solution`
```{shell}
rm people/agarwal.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/people/agarwal.txt'), incorrect_msg="Súbor `agarwal.txt` by sa už nemal nachádzať v `/home/repl/people`. Použili ste správne príkaz `rm`?"),
    has_expr_output(expr = 'ls people', output = '', incorrect_msg = 'V adresári `people` sa stále nachádzajú súbory. Ak ste iba presunuli `agarwal.txt` alebo vytvorili nové súbory, vymažte ich všetky.')
)
```

***

```yaml
type: ConsoleExercise
key: 661633e531
xp: 25
```

`@instructions`
keďže je priečinok `people` teraz prázdny,
použite jediný príkaz na jeho zmazanie.

`@hint`
nezabudnite, že `rm` funguje iba na súbory.

`@solution`
```{shell}
rmdir people

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(has_dir('/home/repl/people'),
              incorrect_msg = "Adresár 'people' by už nemal byť vo vašom domovskom adresári. Použite `rmdir` na jeho odstránenie!")
)
```

***

```yaml
type: ConsoleExercise
key: 89f7ffc1da
xp: 25
```

`@instructions`
keďže priečinok nie je súbor,
na vytvorenie nového (prázdneho) priečinka musíte použiť príkaz `mkdir nazov_priecinka`.
pomocou tohto príkazu vytvorte nový priečinok s názvom `yearly` vo svojom domovskom priečinku.

`@hint`
spustite `mkdir` s názvom priečinka, ktorý chcete vytvoriť.

`@solution`
```{shell}
mkdir yearly

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly', msg="Vo vašom domovskom adresári sa nenachádza žiadny adresár `yearly`. Použite príkaz `mkdir yearly`, aby ste ho vytvorili!")
)
```

***

```yaml
type: ConsoleExercise
key: 013a5ff2dc
xp: 25
```

`@instructions`
teraz, keď priečinok `yearly` existuje,
vytvorte v ňom ďalší priečinok s názvom `2017`,
*bez toho*, aby ste opustili svoj domovský priečinok.

`@hint`
pre podpriečinok, ktorý chcete vytvoriť, použite relatívnu cestu.

`@solution`
```{shell}
mkdir yearly/2017

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly/2017',
            msg="Nedarí sa nájsť priečinok '2017' v '/home/repl/yearly'. Tento priečinok môžete vytvoriť pomocou relatívnej cesty `yearly/2017`.")
)
Ex().success_msg("Výborne! Ukončime túto kapitolu cvičením, ktoré zopakuje niektoré z jej konceptov!")
```

---

## Zhrnutie

```yaml
type: BulletConsoleExercise
key: b1990e9a42
xp: 100
```

Pri analýze dát často vytvárate dočasné súbory.
Namiesto toho, aby ste ich ukladali do svojho domovského priečinka,
ich môžete umiestniť do `/tmp`,
kam ľudia aj programy zvyčajne ukladajú súbory, ktoré potrebujú iba krátko.
(Všimnite si, že `/tmp` sa nachádza priamo pod koreňovým priečinkom `/`,
*nie* pod vaším domovským priečinkom.)
Toto záverečné cvičenie vám ukáže, ako na to.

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
Pomocou `cd` prejdite do `/tmp`.

`@hint`
Nezabudnite, že `cd` znamená „change directory" (zmeniť priečinok) a že absolútna cesta začína znakom '/'.

`@solution`
```{shell}
cd /tmp

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/tmp'),
  has_code('cd +/tmp', incorrect_msg = 'Nachádzate sa v nesprávnom adresári. Použite `cd` na zmenu adresára na `/tmp`.')
)
```

***

```yaml
type: ConsoleExercise
key: 7e6ada440d
xp: 25
```

`@instructions`
Vypíšte obsah `/tmp` *bez* zadania názvu priečinka.

`@hint`
Ak príkazu `ls` nezadáte, čo má vypísať, zobrazí obsah aktuálneho priečinka.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/tmp"),
    has_code("ls", incorrect_msg = "Nevolali ste príkaz `ls` na vygenerovanie zoznamu súborov."),
    check_correct(
      has_expr_output(strict=True),
      has_code("^\s*ls\s*$", incorrect_msg = "Váš príkaz nevygeneroval správny zoznam súborov. Použite `ls` bez`.")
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
Vytvorte nový priečinok s názvom `scratch` vo vnútri `/tmp`.

`@hint`
Na vytváranie priečinkov použite `mkdir`.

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
      has_code('mkdir +scratch', incorrect_msg="Nepodarilo sa nájsť adresár 'scratch' v '/tmp'. Uistite sa, že správne používate `mkdir`.")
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
Presuňte `/home/repl/people/agarwal.txt` do `/tmp/scratch`.
Odporúčame použiť skratku `~` pre domovský priečinok a pre druhú cestu radšej relatívnu cestu než absolútnu.

`@hint`


`@solution`
```{shell}
mv ~/people/agarwal.txt scratch

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/tmp'),
    check_file('/tmp/scratch/agarwal.txt', missing_msg="Nenašiel sa súbor 'agarwal.txt' v '/tmp/scratch'. Použite `mv` so súborom `~/people/agarwal.txt` ako prvým parametrom a `scratch` ako druhým.")
)
Ex().success_msg("Týmto končí 1. kapitola kurzu Introduction to Shell! Poďte rýchlo na ďalšiu kapitolu, kde sa dozviete viac o manipulácii s dátami!")
```
