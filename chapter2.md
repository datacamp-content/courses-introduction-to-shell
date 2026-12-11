---
title: Maʼlumotlar bilan işlaş
description: >-
  Oldingi bobda körgan buyruqlar fayl tizimidagi obyektlarni köçiriş imkonini
  berdi. Bu bobda esa oşa fayllardagi maʼlumotlar bilan işlaşni örganasiz. Biz
  foydalanadigan vositalar ança sodda, lekin mustahkam asos bölib xizmat qiladi.
lessons:
  - nb_of_exercises: 12
    title: Fayl tarkibini qanday körsam böladi?
---

## Fayl mazmunini qanday körsam böladi?

```yaml
type: ConsoleExercise
key: 8acc09ede3
xp: 100
```

Fayllarni qayta nomlaş yoki öçirişdan oldin
ularning mazmunini körib çiqişingiz mumkin.
Buning eng oson yöli `cat` buyruğidan foydalanışdir,
u fayllar mazmunini ekranga çiqaradi.
(Uning nomi "concatenate", yaʼni "bir-biriga ulaş" sözining qisqartmasi,
çunki u nomi berilgan barça fayllarni birin-ketin ekranga çiqaradi.)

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
`course.txt` fayli mazmunini ekranga çiqaring.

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
    has_expr_output(incorrect_msg="Buyrug‘ingiz to‘g‘ri natijani bermadi. `cat` buyrug‘idan keyin `course.txt` faylining nomini yozdingizmi?")
)
Ex().success_msg("Ajoyib! Keling, fayl tarkibini ko‘rishning boshqa usullarini ko‘rib chiqamiz.")
```

---

## Fayl tarkibini qismlarga bölib qanday körsam böladi?

```yaml
type: ConsoleExercise
key: d8a30a3f81
xp: 100
```

Katta fayllarni `cat` bilan çiqarib, natijani aylantirib körişingiz mumkin,
ammo odatda natijani **sahifalab** köriş qulayroq.
Buning uçun dastlab `more` buyrugʼi işlatilgan,
keyin esa uning örnini yanada kuçliroq `less` buyrugʼi egallagan.
(Bunday nomlaş Unix olamida hazil hisoblanadi.)
Faylni `less` bilan körganingizda,
bir vaqtda bir sahifa körsatiladi;
keyingi sahifaga ötiş uçun probelni bosing yoki çiqiş uçun `q` yozing.

Agar `less` buyrugʼiga bir neçta fayl nomini bersangiz,
keyingi faylga ötiş uçun `:n` (ikki nuqta va kiçik 'n' harfi),
avvalgi faylga qaytiş uçun `:p`,
çiqiş uçun esa `:q` yozing.

Eslatma: Agar `less` işlatilgan maşqlarning yeçimlarini körsangiz,
oxirida sahifalaşni *öçiradigan* qöşimça buyruqni körasiz.
Bu yeçimlaringizni samarali tekşirişimiz uçun kerak.

`@instructions`
Bu ikki faylni körsatilgan tartibda köriş uçun `less seasonal/spring.csv seasonal/summer.csv` buyrugʼidan foydalaning.
Keyingi sahifaga ötiş uçun probelni bosing, ikkinçi faylga ötiş uçun `:n`, çiqiş uçun esa `:q` yozing.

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
                 incorrect_msg='`less` buyrug‘i va fayl nomlaridan foydalaning. `:n` sizni keyingi faylga o‘tkazishini unutmang.'),
        has_code(r'\s*less\s+seasonal/summer\.csv\s+seasonal/spring\.csv\s*')
    )
)
```

---

## Faylning boş qismini qanday körsam böladi?

```yaml
type: MultipleChoiceExercise
key: 82bdc9af65
lang: shell
xp: 50
skills:
  - 1
```

Aksariyat maʼlumotlar olimlari yangi maʼlumotlar töplamini tahlil qilişdan avval
unda qanday maydonlar va bu maydonlarda qanday qiymatlar borligini aniqlaydi.
Agar maʼlumotlar töplami maʼlumotlar bazasi yoki elektron jadvaldan eksport qilingan bölsa,
u köpinça **vergul bilan ajratilgan qiymatlar** (CSV) formatida saqlanadi.
Unda nimalar borligini tez bilib oliş uçun dastlabki bir neça qatorga qarang.

Buni shellʼda `head` buyrugʻi yordamida bajarişimiz mumkin.
Nomidan ham bilinib turibdiki,
u faylning dastlabki bir neça qatorini çiqaradi
(bunda "bir neça" 10 tani anglatadi),
yaʼni quyidagi buyruq:

```{shell}
head seasonal/summer.csv
```

quyidagini körsatadi:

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

Agar faylda 10 ta qator bölmasa, `head` nima qiladi?
(Buni biliş uçun undan `people/agarwal.txt` faylining boş qismini körib çiqişda foydalaning.)

`@possible_answers`
- Fayl juda qisqa bölgani uçun xatolik xabarini çiqaradi.
- Mavjud qatorlarning barçasini körsatadi.
- Jami 10 ta qator bölişi uçun yetarli miqdorda böş qator çiqaradi.

`@hint`
U qanday eng foydali işni bajarişı mumkin?

`@pre_exercise_code`
```{python}

```

`@sct`
```{shell}
Ex().has_chosen(2, ["Noto‘g‘ri: bu uning qila oladigan eng foydali ishi emas.",
                    "To‘g‘ri!",
                    "Noto‘g‘ri: buni oxirida bir nechta bo‘sh qatorlar bilan tugagan fayldan farqlab bo‘lmaydi."])
```

---

## Qanday qilib kamroq yozişim mumkin?

```yaml
type: BulletConsoleExercise
key: 0b7b8ca8f7
xp: 100
```

Shellʼning qulay vositalaridan biri **tab bilan töldiriş**dir.
Fayl nomini yoza boşlab, tab tugmasini bossangiz,
shell yölni avtomatik töldirişga harakat qiladi.
Masalan,
`sea` deb yozib, tab tugmasini bossangiz,
u `seasonal/` katalog nomini töldiradi (oxiriga qiya çiziq qöyib).
Söng `a` harfini yozib, tab tugmasini bossangiz,
yöl `seasonal/autumn.csv` şaklida töldiriladi.

Agar yöl bir neçta variantga mos kelsa,
masalan, `seasonal/s`,
tab tugmasini ikkinçi marta bosiş mumkin bölgan variantlar röyxatini körsatadi.
Yölni aniqlaş uçun yana bir yoki ikki belgi yozib,
keyin tab tugmasini bossangiz,
nomning qolgan qismi töldiriladi.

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
Fayl nomini töliq yozmasdan `head seasonal/autumn.csv` buyruğini işga tuşiring.

`@hint`
Yölning kerakli qismini yozing, tab tugmasini bosing va takrorlang.

`@solution`
```{shell}
head seasonal/autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Tekshiruvchi buyrug‘ingizda to‘g‘ri natijani topa olmadi. `head` buyrug‘ini `seasonal/autumn.csv` faylida qo‘llaganingizga ishonchingiz komilmi?")
)
```

***

```yaml
type: ConsoleExercise
key: e249266733
xp: 50
```

`@instructions`
Fayl nomini töliq yozmasdan `head seasonal/spring.csv` buyruğini işga tuşiring.

`@hint`
Yölning kerakli qismini yozing, tab tugmasini bosing va takrorlang.

`@solution`
```{shell}
head seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_expr_output(incorrect_msg="Tekshiruvchi buyrug‘ingizda to‘g‘ri natijani topa olmadi. `head` buyrug‘ini `seasonal/spring.csv` faylida ishlatganingizga ishonchingiz komilmi?")
)
Ex().success_msg("Yaxshi ish! Avtomatik to‘ldirishdan foydalanishga ko‘nikib olsangiz, u sizga ko‘p vaqt tejaydi!")

```

---

## Buyruqlar nima qilişini qanday boşqarişim mumkin?

```yaml
type: ConsoleExercise
key: 9eb608f6c9
xp: 100
```

Har doim ham faylning dastlabki 10 qatorini körmoqçi bölmaysiz,
şuning uçun shell **buyruq qatori bayroği** (yoki qisqaça "bayroq")
yordamida `head` buyruği işlaşini özgartirişga imkon beradi.
Quyidagi buyruqni bajarsangiz:

```{shell}
head -n 3 seasonal/summer.csv
```

`head` faylning faqat dastlabki uç qatorini körsatadi.
Agar `head -n 100` buyrugʻini bajarsangiz,
u dastlabki 100 qatorni körsatadi (faylda şunça qator bölsa),
va hokazo.

Bayroq nomi odatda uning vazifasini bildiradi
(masalan, `-n` qatorlar sonini, yaʼni "**n**umber of lines"ni anglatadi).
Buyruq bayroqlari `-` va undan keyingi bitta harfdan iborat bölişi şart emas,
ammo bu keng tarqalgan qoidadir.

Eslatma: barça bayroqlarni fayl nomlaridan *oldin* yazış yaxşi uslub hisoblanadi,
şuning uçun bu kursda
faqat şunday yozilgan javoblar qabul qilinadi.

`@instructions`
`seasonal` katalogidagi `winter.csv` faylining dastlabki 5 qatorini körsating.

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
        has_expr_output(incorrect_msg="`seasonal/winter.csv` faylida `head` buyrug‘ini ishlatganingizga ishonchingiz komilmi?"),
        has_expr_output(strict=True, incorrect_msg="`-n 5` bayrog‘idan foydalanganingizga ishonchingiz komilmi?")
    ),
    check_not(has_output("2017-02-17,incisor"), incorrect_msg = "`-n 5` bayrog‘idan foydalanganingizga ishonchingiz komilmi?")
)
Ex().success_msg("Ajoyib! Ushbu usul yordamida kattaroq matnli fayllarni ko‘rib chiqmoqchi bo‘lsangiz, shell’ingiz ishdan chiqishining oldini olishingiz mumkin.")
```

---

## Katalog içidagi barça elementlarni qanday röyxatlaş mumkin?

```yaml
type: ConsoleExercise
key: f830d46419
xp: 100
```

Katalog içidagi hamma narsani,
qançalik içkarida joylaşganidan qatʼi nazar,
köriş uçun `ls` buyruğiga `-R` bayroğini qöşişingiz mumkin
(bu "rekursiv" degani).
Uy katalogingizda `ls -R` buyrüğini bajarsangiz,
quyidagiga öxşaş natijani körasiz:

```
backup          course.txt      people          seasonal

./backup:

./people:
agarwal.txt

./seasonal:
autumn.csv      spring.csv      summer.csv      winter.csv
```

Bunda joriy darajadagi barça fayl va kataloglar,
söng har bir içki katalogdagi barça elementlar
va şu tariqa keyingilari ham körsatiladi.

`@instructions`
Elementlarni farqlaşingiz uçun
`ls` buyrüğining yana bir `-F` bayroği har bir katalog nomidan keyin `/`,
işga tuşiriş mumkin bölgan har bir dastur nomidan keyin esa `*` çiqaradi.
Uy katalogingiz içidagi hamma narsani köriş uçun `ls` buyrüğini `-R` va `-F` bayroqlari
hamda uy katalogingizning mutlaq yöli bilan bajaring.
(Bayroqlar tartibi muhim emas, lekin katalog nomi oxirida kelişi kerak.)

`@hint`
Uy katalogingizni `~`, `.` yoki uning mutlaq yöli yordamida körsatişingiz mumkin.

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
  has_expr_output(incorrect_msg='`/home/repl` yo‘lidan foydalanib, `ls -R -F` yoki `ls -F -R` buyrug‘ini ishlating.'),
  has_expr_output(expr = "ls -R -F .", incorrect_msg='`/home/repl` yo‘lidan foydalanib, `ls -R -F` yoki `ls -F -R` buyrug‘ini ishlating.')
)
Ex().success_msg("Bu ancha zo‘r umumiy ko‘rinish, shunday emasmi?")
```

---

## Buyruq haqida qanday yordam olsam böladi?

```yaml
type: BulletConsoleExercise
key: 7b90b8a7cd
xp: 100
```

Buyruqlar nima qilişini biliş uçun
ilgari `man` buyruğidan foydalanilgan
(inglizça "manual" – qöllanma sözining qisqartmasi).
Masalan,
`man head` buyruği quyidagi maʼlumotni çiqaradi:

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

`man` avtomatik ravişda `less` dasturini işga tuşiradi,\şuning uçun maʼlumotni varaqlab köriş uçun probelni,
çiqiş uçun esa `:q` tugmalarini bosişingiz kerak bölişi mumkin.

`NAME` ostidagi bir qatorli tavsif buyruq nima qilişini qisqaça aytadi,
`SYNOPSIS` ostidagi xulosa esa buyruq qabul qiladigan barça bayroqçalarni körsatadi.
Ixtiyoriy elementlar kvadrat qavslar içida `[...]` körsatiladi,
muqobil variantlar `|` bilan ajratiladi,
takrorlanişi mumkin bölgan elementlar esa `...` bilan körsatiladi.
Demak, `head` qöllanmasiga köra, siz *yo* `-n` bilan qatorlar sonini,
yo `-c` bilan baytlar sonini berişingiz,
şuningdek, istalgan miqdorda fayl nomlarini körsatişingiz mumkin.

Unix qöllanmasining qiyin tomoni şundaki, nima izlayotganingizni bilişingiz kerak.
Agar bilmasangiz,
[Stack Overflow](https://stackoverflow.com/) saytida qidirişingiz,
DataCamp Slack kanallarida savol berişingiz
yoki özingiz bilgan buyruqlarning `SEE ALSO` bölimlarini körişingiz mumkin.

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
`-n` bayroqçasi bilan işlatiladigan son oldiga `+` belgisini qöyiş nima qilişini biliş uçun
`tail` buyruğining qöllanma sahifasini öqing.
(Pastga varaqladem uçun probelni bosişni va çiqiş uçun `q` terişni unutmang.)

`@hint`
Eslab qoling: `man` – "manual" sözining qisqartmasi.

`@solution`
```{shell}
# Run the following command *without* '| cat':
man tail | cat

```

`@sct`
```{python}
Ex().has_code(r'\s*man\s+tail.*', incorrect_msg='`man` va buyruq nomidan foydalaning.')
```

***

```yaml
type: ConsoleExercise
key: 6a07958ae0
xp: 50
```

`@instructions`
`seasonal/spring.csv` faylining dastlabki olti qatoridan *taşqari* barça qatorlarini körsatiş uçun `tail` buyrüğini `-n +7` bayroqçasi bilan işlating.

`@hint`
Körsatiladigan qatorlar soni oldiga '+' belgisini qöying.

`@solution`
```{shell}
tail -n +7 seasonal/spring.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_output('2017-09-07,molar', incorrect_msg="`tail` buyrug‘ini `seasonal/spring.csv` faylida bajaryapsizmi?"),
    has_expr_output(strict=True, incorrect_msg="`-n +7` bayrog‘idan foydalanganingizga ishonchingiz komilmi?")
)
```

---

## Fayldan ustunlarni qanday tanlaş mumkin?

```yaml
type: MultipleChoiceExercise
key: 925e9d645a
xp: 50
```

`head` va `tail` matnli fayldan satrlarni tanlaş imkonini beradi.
Ustunlarni tanlaş uçun esa
`cut` buyruğidan foydalanishingiz mumkin.
Uning bir neçta opsiyasi bor (ularni `man cut` orqali örganing),
lekin eng köp işlatiladigani quyidagiça:

```{shell}
cut -f 2-5,8 -d , values.csv
```

Bu buyruq
"vergulni ajratgiç sifatida işlatib,
2-ustundan 5-ustungacha va 8-ustunni tanlaş" degani.
`cut` ustunlarni körsatiş uçun `-f` ("maydonlar"),
ajratgiçni körsatiş uçun esa `-d` ("ajratgiç") opsiyasidan foydalanadi.
Ajratgiçni körsatiş kerak, çunki ayrim fayllarda ustunlar boşliq, tabulyatsiya yoki ikki nuqta bilan ajratiladi.

<hr>

`spring.csv` faylidagi birinçi ustunni (sanalarni) qaysi buyruq tanlaydi?

`@possible_answers`
- `cut -d , -f 1 seasonal/spring.csv`
- `cut -d, -f1 seasonal/spring.csv`
- Yuqoridagilardan istalgani.
- Yuqoridagilardan heç biri, çunki `-f` `-d` dan oldin kelişi kerak.

`@hint`
Bayroqlar tartibi ahamiyatga ega emas.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Ha, lekin bu hammasi emas', 'Ha, lekin bu hammasi emas', 'To‘g‘ri! Bayroqdan keyin bo‘sh joy qo‘shish yaxshi uslub, ammo majburiy emas.', 'Yo‘q, bayroqlarning tartibi muhim emas'])
```

---

## cut nima qila olmaydi?

```yaml
type: MultipleChoiceExercise
key: b9bb10ae87
xp: 50
```

`cut` oddiy buyruq.
Xususan,
u qöştirnoq içidagi satrlarni tuşunmaydi.
Masalan, faylingiz quyidagiça bölsa:

```
Name,Age
"Johel,Ranjit",28
"Sharma,Rupinder",26
```

unda:

```{shell}
cut -f 2 -d , everyone.csv
```

quyidagini çiqaradi:

```
Age
Ranjit"
Rupinder"
```

Yaʼni hammaning yoşini emas,
çunki u familiya va ism orasidagi vergulni ustun ajratgiçi deb hisoblaydi.

<hr>

`cut -d : -f 2-4` quyidagi satr uçun qanday natija çiqaradi:

```
first:second:third:
```

(Oxiridagi ikki nuqtaga eʼtibor bering.)

`@possible_answers`
- `second`
- `second:third`
- `second:third:`
- Yuqoridagilarning heç biri, çunki törtta maydon yöq.

`@hint`
Oxiridagi ikki nuqtaga eʼtibor bering.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(3, ['Yo‘q, yana bor.', 'Yo‘q, yana bor.', 'To‘g‘ri! Oxiridagi ikki nuqta bo‘sh to‘rtinchi maydonni hosil qiladi.', 'Yo‘q, `cut` qo‘lidan kelganini qiladi.'])
```

---

## Buyruqlarni qanday takrorlaş mumkin?

```yaml
type: TabConsoleExercise
key: 32c0d30049
xp: 100
```

Shellʼdan foydalanişning eng katta afzalliklaridan biri –
amallarni takroran bajariş osonligidir.
Bir neçta buyruqni bajarganingizdan söng,
yuqoriga yöngan strelka tugmasi bilan ularga qaytişingiz mumkin.
Buyruqlarni tahrirlaş uçun çap va öng strelka hamda delete tugmalaridan foydalanişingiz mumkin.
Söng return tugmasi özgartirilgan buyruqni bajaradi.

Bundan ham qulaii, `history` yaqinda bajargan buyruqlaringiz röyxatini çiqaradi.
Muayyan buyruqni qayta bajariş oson bölişi uçun har birining oldida tartib raqami turadi:
tarixdagi 55-buyruqni qayta bajariş uçun `!55` deb yozing (agar şunça buyruq mavjud bölsa).
Undov belgisi va undan keyin buyruq nomini yozib ham buyruqni qayta bajariş mumkin,
masalan, `!head` yoki `!cut`.
Bunda oşa buyruqning oxirgi qöllangan varianti qayta bajariladi.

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
Uy katalogingizda `head summer.csv` buyrüğini bajaring (u xato berişi kerak).

`@hint`
Mos fayl nomi bölmasa, Tab bilan töldiriş işlamaydi.

`@solution`
```{shell}
head summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_code(r'\s*head\s+summer.csv\s*', incorrect_msg="`head` va fayl nomi `summer.csv` dan foydalaning. Xato chiqsa, xavotir olmang. Shunday bo‘lishi kerak.")
)
```

***

```yaml
type: ConsoleExercise
key: cba6bf99a5
xp: 20
```

`@instructions`
`seasonal` katalogiga öting.

`@hint`
Esingizda bölsin, `cd` "change directory" degani.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Agar joriy ishchi katalogingiz (`pwd` buyrug‘i bilan bilib olishingiz mumkin) `/home/repl` bo‘lsa, `cd seasonal` buyrug‘i bilan `seasonal` papkasiga o‘tishingiz mumkin.")
)

```

***

```yaml
type: ConsoleExercise
key: 74f5c8d2fc
xp: 20
```

`@instructions`
`head` buyrüğini `!head` bilan qayta bajaring.

`@hint`
`!` va undan keyingi matn orasiga boşliq qoymang.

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
                        incorrect_msg='`head` buyrug‘ini takrorlash uchun `!head` dan foydalaning.'),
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
Nimalar bajarganingizni kör iş uçun `history` buyrüğidan foydalaning.

`@hint`
Eʼtibor bering, `history` eng sönggi buyruqlarni oxirida körsatadi, şuning uçun ular buyruq bajarilganda ekraningizda qoladi.

`@solution`
```{shell}
history

```

`@sct`
```{python}
Ex().has_code(r'history', incorrect_msg='Avvalgi buyruqlar roʻyxatini olish uchun `history` buyrugʻidan bayroqlarsiz foydalaning.')
```

***

```yaml
type: ConsoleExercise
key: 0629b2adf3
xp: 20
```

`@instructions`
`!` belgisidan keyin buyruq raqamini yozib, `head` buyrüğini yana qayta bajaring.

`@hint`
`!` va undan keyingi matn orasiga *boşliq qoymang*.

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
                        incorrect_msg='Tarixdagi oxirgi `head` buyrug‘ini qayta ishga tushirish uchun `!<a_number>` dan foydalandingizmi?'),
        # The head cmd should appear twice, at positions 1 and 3, though this will change 
        # if the student typed a wrong answer.
        # Since we're also checking output, this should be niche enough to ignore.
        has_code(r'!3'),
        has_code(r'!1') 
    )
)
Ex().success_msg("Barakalla! Keyingisiga o‘ting!")
```

---

## Muayyan qiymatlar bor qatorlarni qanday tanlayman?

```yaml
type: BulletConsoleExercise
key: adf1516acf
xp: 100
```

`head` va `tail` qatorlarni,
`cut` ustunlarni,
`grep` esa tarkibiga qarab qatorlarni tanlaydi.
Eng sodda shaklda
`grep` matn va undan keyin bir yoki bir neçta fayl nomini qabul qiladi
hamda şu matn bor bölgan barça qatorlarni çiqaradi.
Masalan,
`grep bicuspid seasonal/winter.csv`
buyruği `winter.csv` faylidan "bicuspid" bor qatorlarni çiqaradi.

`grep` andozalarni ham izlaya oladi;
ularni keyingi kursda örganamiz.
Hozir esa `grep` buyruğining köproq işlatiladigan bayroqlari muhimroq:

- `-c`: mos qatorlarning özini emas, sonini çiqariş
- `-h`: bir neçta faylda qidirganda fayl nomlarini *çiqarmaslik*
- `-i`: katta-kiçik harflarni farqlamaslik (masalan, "Regression" va "regression" ni mos deb hisoblaş)
- `-l`: mos qatorlarni emas, ular bor fayllar nomlarini çiqariş
- `-n`: mos qatorlarning raqamlarini çiqariş
- `-v`: moslikni teskarilaş, yaʼni faqat mos *kelmaydigan* qatorlarni körsatiş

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
Uy katalogingizda bitta buyruqni işga tuşirib, `seasonal/autumn.csv` faylidagi `molar` sözi bor barça qatorlarni çiqaring. Bayroqlardan foydalanmang.

`@hint`
`grep` bilan birga izlayotgan sözingiz va qidiriladigan fayl yoki fayllar nomini kiriting.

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
      has_code("grep", incorrect_msg = "`grep` funksiyasini chaqirdingizmi?"),
      has_code("molar", incorrect_msg = "`molar` so‘zini qidirdingizmi?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "`seasonal/autumn.csv` faylini qidirdingizmi?")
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
Moslikni teskarilab, `seasonal/spring.csv` faylidan `molar` sözi *yöq* barça qatorlarni toping va ularning raqamlarini körsating.
Unutmang, barça bayroqlarni fayl nomlari yoki "molar" kabi qidiruv sözidan *oldin* yöziş yaxşi uslub hisoblanadi.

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
      has_code("grep", incorrect_msg = "`grep` buyrug‘ini chaqirdingizmi?"),
      has_code("-v", incorrect_msg = "`-v` yordamida moslikni teskari qildingizmi?"),
      has_code("-n", incorrect_msg = "`-n` yordamida satr raqamlarini ko‘rsatdingizmi?"),
      has_code("molar", incorrect_msg = "`molar` so‘zini qidirdingizmi?"),
      has_code("seasonal/spring.csv", incorrect_msg = "`seasonal/spring.csv` faylini qidirdingizmi?")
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
`autumn.csv` va `winter.csv` fayllarida jami neçta qatorda `incisor` sözi borligini hisoblang.
(Yana uy katalogingizdan bitta buyruqni işga tuşiring.)

`@hint`
Qatorlarni sanaş uçun `grep` bilan `-c` bayroğini işlatişni unutmang.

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
      has_code("grep", incorrect_msg = "`grep` ni chaqirdingizmi?"),
      has_code("-c", incorrect_msg = "`-c` bilan hisoblarni oldingizmi?"),
      has_code("incisor", incorrect_msg = "`incisor` ni qidirdingizmi?"),
      has_code("seasonal/autumn.csv", incorrect_msg = "`seasonal/autumn.csv` faylidan qidirdingizmi?"),
      has_code("seasonal/winter.csv", incorrect_msg = "`seasonal/winter.csv` faylidan qidirdingizmi?")
    )
  )
)
```

---

## Nega maʼlumotlarni matn sifatida işlaş har doim ham xavfsiz emas?

```yaml
type: MultipleChoiceExercise
key: 11914639fc
xp: 50
```

`cut` qöllanmasining `SEE ALSO` bölimida `paste` buyruği tilga olingan.
Undan maʼlumot fayllarini kesiş örniga birlaştiriş uçun foydalanib böladi.

<hr>

`paste` qöllanmasini öqing,
söng vergulni ajratgıç sifatida işlatib, kuz va qiş maʼlumotlari fayllarini
`paste` yordamida bitta jadvalga birlaştiring.
Maʼlumotlar tahlili nuqtayi nazaridan natijada qanday muammo bor?

`@possible_answers`
- Ustun sarlavhalari takrorlangan.
- Oxirgi bir neçta qatorda ustunlar soni notöğri.
- `winter.csv` faylidagi ayrim maʼlumotlar yetişmaydi.

`@hint`
Agar `paste` natijasini vergulni ajratgıç sifatida işlatib `cut` bilan kessangiz,
toğri javob çiqadimi?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = 'To‘g‘ri, ammo bu albatta xato degani emas.'
correct2 = 'To‘g‘ri: satrlarni ustunlar bilan birlashtirish boshida ikkita emas, faqat bitta bo‘sh ustun hosil qiladi.'
err3 = 'Yo‘q, qishki ma’lumotlarning barchasi mavjud.'
Ex().has_chosen(2, [err1, correct2, err3])
```
