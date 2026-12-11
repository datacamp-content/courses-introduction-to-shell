---
title: Toplu işlov beriş
description: >-
  Shell buyruqlarining aksariyati bir vaqtda köp faylga işlov beradi. Bu bobda
  öz konveyerlaringizda ham buni qanday bajarişni örganasiz. Şuningdek, shell
  maʼlumotlarni saqlaş uçun özgaruvçilardan qanday foydalanishini körasiz.
lessons:
  - nb_of_exercises: 10
    title: Shell maʼlumotlarni qanday saqlaydi?
---

## Shell maʼlumotlarni qanday saqlaydi?

```yaml
type: MultipleChoiceExercise
key: e4d5f4adea
xp: 50
```

Boşqa dasturlar kabi shell ham maʼlumotlarni özgaruvçilarda saqlaydi.
Ularning baʼzilari
**muhit özgaruvçilari** deb ataladi va
har doim mavjud böladi.
Muhit özgaruvçilarining nomlari odatda katta harflarda yoziladi,
quyida esa eng köp işlatiladigan ayrimlari körsatilgan.

| Özgaruvçi | Vazifasi                           | Qiymati               |
|----------|-----------------------------------|-----------------------|
| `HOME`   | Foydalanuvçinin uy katalogi        | `/home/repl`          |
| `PWD `   | Joriy işçi katalog                 | `pwd` buyruği bilan bir xil |
| `SHELL`  | Qaysi shell dasturi işlatilayotgani | `/bin/bash`           |
| `USER`   | Foydalanuvçi IDʼsi                 | `repl`                |

Töliq röyxatni körmek uçun (u ança uzun)
shellʼda `set` deb yozing.

<hr>

Buyruqlar tarixida neçta eski buyruq saqlanişini belgilovçi `HISTFILESIZE` qiymatini körsatiş uçun
`set` va `grep` buyruqlarini pipe orqali birlaştiring.
Uning qiymati qança?

`@possible_answers`
- 10
- 500
- [2000]
- Bu özgaruvçi mövcud emas.

`@hint`
Kerakli qatorni oliş uçun `set | grep HISTFILESIZE` dan foydalaning.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Yo‘q: qobiq bundan ko‘proq buyruqlar tarixini saqlaydi."
err2 = "Yo‘q: qobiq bundan ko‘proq buyruqlar tarixini saqlaydi."
correct3 = "To‘g‘ri: bu tizimda qobiq sukut bo‘yicha oldingi 2000 ta buyruqni saqlaydi."
err4 = "Yo‘q: `HISTFILESIZE` o‘zgaruvchisi mavjud."
Ex().has_chosen(3, [err1, err2, correct3, err4])
```

---

## Özgaruvçi qiymatini qanday çap etaman?

```yaml
type: ConsoleExercise
key: afae0f33a7
xp: 100
```

Özgaruvçi qiymatini aniqlaşning osonroq yöli – argumentlarini çap etuvçi `echo` buyruğidan foydalan iş. Quyidagini kiritsangiz:

```{shell}
echo hello DataCamp!
```

quyidagi natija çap etiladi:

```
hello DataCamp!
```

Agar özgaruvçi qiymatini çap etiş uçun quyidagini kiritsangiz:

```{shell}
echo USER
```

özgaruvçinin nomi, yaʼni `USER` çap etiladi.

Özgaruvçi qiymatini oliş uçun uning oldiga `$` dollar belgisini qöyiş kerak. Quyidagini kiritsangiz:

```{shell}
echo $USER
```

quyidagi natija çap etiladi:

```
repl
```

Bu qoida hamma joyda amal qiladi:
`X` nomli özgaruvçinin qiymatini oliş uçun
`$X` deb yoziş kerak.
(Bu shell "X nomli fayl" nazarda tutilyaptimi
yoki "X nomli özgaruvçinin qiymati" nazarda tutilyaptimi, farqlaşi uçun kerak.)

`@instructions`
`OSTYPE` özgaruvçisida siz foydalanayotgan operatsion tizim turining nomi saqlanadi.
Uning qiymatini `echo` yordamida körsating.

`@hint`
`OSTYPE` özgaruvçisidan oldin `$` belgisini qöyib, `echo` buyruğini çaqiring.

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
            has_code('echo', incorrect_msg="`echo` buyrug‘idan foydalandingizmi?"),
            has_code('OSTYPE', incorrect_msg="`OSTYPE` muhit o‘zgaruvchisini chop etdingizmi?"),
            has_code(r'\$OSTYPE', incorrect_msg="`OSTYPE` oldiga `$` belgisini qo‘yganingizga ishonch hosil qiling.")
        )
    )
)
Ex().success_msg("Muhit o‘zgaruvchilarini a’lo darajada chop etdingiz! Juda yaxshi boshladingiz. Davom etamiz!")
```

---

## Shell maʼlumotni yana qanday saqlaydi?

```yaml
type: BulletConsoleExercise
key: e925da48e4
xp: 100
```

Özgaruvçinin yana bir turi **shell özgaruvçisi** deb ataladi.
U dasturlaş tilidagi mahalliy özgaruvçiga öxşaydi.

Shell özgaruvçisini yaratiş uçun
tözgaruvçi nomiga qiymat beriş kifoya:

```{shell}
training=seasonal/summer.csv
```

Bunda `=` belgisidan oldin ham, keyin ham böş joy *qoldirmang*.
Şundan söng özgaruvçi qiymatini quyidagiça tekşirishingiz mumkin:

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
`testing` nomli özgaruvçi yarating va unga `seasonal/winter.csv` qiymatini bering.

`@hint`
Özgaruvçi nomi va qiymati orasida böş joy *bölmasligi* kerak.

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
#         incorrect_msg="Have you used `testing=seasonal/winter.csv` to define the `testing` variable?"
#     )
# )
Ex().multi(
    has_cwd('/home/repl'),
    multi(
        has_code('testing', incorrect_msg='`testing` nomli shell o‘zgaruvchisini aniqladingizmi?'),
        has_code('testing=', incorrect_msg='`testing` dan keyin bo‘sh joy qoldirmasdan, bevosita `=` belgisini yozdingizmi?'),
        has_code('=seasonal/winter\.csv', incorrect_msg='`testing` qiymatini `seasonal/winter.csv` qilib belgiladingizmi?')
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
`seasonal/winter.csv` faylining birinçi qatorini oliş uçun `head -n 1 SOMETHING` buyruğidan foydalaning.
Fayl nomi örniga `testing` özgaruvçisining qiymatini işlating.

`@hint`
Faqat `testing` emas, balki `$testing` işlatişni unutmang
(özgaruvçi qiymatini oliş uçun `$` kerak).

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
    has_code(r'\$testing', incorrect_msg="Qobiq o‘zgaruvchisi `$testing`dan foydalanishni ko‘rsatdingizmi?"),
    check_correct(
        has_output('^Date,Tooth\s*$'),
        multi(
            has_code('head', incorrect_msg="`head` buyrug‘ini chaqirdingizmi?"),
            has_code('-n', incorrect_msg="Qatorlar sonini `-n` yordamida chekladingizmi?"),
            has_code(r'-n\s+1', incorrect_msg="`-n 1` yordamida 1 ta qatorni qoldirishni tanladingizmi?")     
        )
    )
)
Ex().success_msg("Ajoyib! Endi buyruqlarni qanday oson takrorlash mumkinligini ko‘rib chiqamiz.")
```

---

## Buyruqni qanday qilib köp marta takrorlaş mumkin?

```yaml
type: ConsoleExercise
key: 920d1887e3
xp: 100
```

Shell özgaruvçilari buyruqlarni köp marta takrorlaydigan
**sikllarda** ham işlatiladi.
Agar quyidagi buyruqni bajarsak:

```{shell}
for filetype in gif jpg png; do echo $filetype; done
```

quyidagi natijani olamiz:

```
gif
jpg
png
```

Siklning quyidagi jihatlariga eʼtibor bering:

1. Tuzilma: `for` ...özgaruvçi... `in` ...röyxat... `; do` ...sikl tanasi... `; done`
2. Siklda işlov beriladigan elementlar röyxati (bizning misolimizda `gif`, `jpg` va `png` sözlari).
3. Sikl ayni paytda qaysi elementga işlov berayotganini saqlovçi özgaruvçi (bizning misolimizda `filetype`).
4. İşlov berişni bajaradigan sikl tanasi (bizning misolimizda `echo $filetype`).

Eʼtibor bering, sikl tanasida özgaruvçi qiymatini oliş uçun `filetype` emas, `$filetype` işlatiladi,
bu boşqa shell özgaruvçilarida ham şunday.
Nuqtali vergullar qayerga qöyilganiga ham eʼtibor bering:
birinçisi röyxat bilan `do` kalit sözi orasiga,
ikkinçisi esa sikl tanasi bilan `done` kalit sözi orasiga qöyiladi.

`@instructions`
Siklni quyidagilarni çiqaradigan qilib özgartiring:

```
docx
odt
pdf
```

Sikl özgaruvçisining nomi sifatida `filetype` dan foydalaning.

`@hint`
Kiriş matnidagi kod tuzilmasidan foydalaning, rasm fayli turlarini hujjat fayli turlariga almashtiring.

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
      has_code('for', incorrect_msg='`for` deb yozdingizmi?'),
      has_code('filetype', incorrect_msg='Sikl o‘zgaruvchisi sifatida `filetype`dan foydalandingizmi?'),
      has_code('in', incorrect_msg='Fayl turlari ro‘yxatidan oldin `in`dan foydalandingizmi?'),
      has_code('docx odt pdf', incorrect_msg='`docx`, `odt` va `pdf` bo‘ylab aynan shu tartibda sikl bajardingizmi?'),
      has_code(r'pdf\s*;', incorrect_msg='Siklning oxirgi elementidan keyin nuqtali vergul qo‘ydingizmi?'),
      has_code(r';\s*do', incorrect_msg='Birinchi nuqtali verguldan keyin `do`dan foydalandingizmi?'),
      has_code('echo', incorrect_msg='`echo` buyrug‘ini bajardingizmi?'),
      has_code(r'\$filetype', incorrect_msg='`$filetype`ni chiqarib berdingizmi?'),
      has_code(r'filetype\s*;', incorrect_msg='Sikl tanasidan keyin nuqtali vergul qo‘ydingizmi?'),
      has_code('; done', incorrect_msg='`done` bilan yakunladingizmi?')
    )
  )
)
Ex().success_msg("Sikl yozishda zo‘r ish! Bir xil ishni yuzlab yoki minglab marta bajarish kerak bo‘lsa, sikllar juda qo‘l keladi.")
```

---

## Buyruqni har bir fayl uchun qanday takrorlash mumkin?

```yaml
type: ConsoleExercise
key: 8468b70a71
xp: 100
```

Sikl yozishda ishlov bermoqchi bo'lgan fayllar nomlarini kiritishingiz mumkin,
ammo odatda niqob belgilaridan foydalanish yaxshiroq.
Konsolda ushbu siklni ishga tushirib ko'ring:

```{shell}
for filename in seasonal/*.csv; do echo $filename; done
```

U quyidagilarni chiqaradi:

```
seasonal/autumn.csv
seasonal/spring.csv
seasonal/summer.csv
seasonal/winter.csv
```

Chunki shell siklni bajarishdan oldin `seasonal/*.csv` ifodasini
shu to'rtta fayl nomi ro'yxatiga kengaytiradi.

`@instructions`
Niqob ifodasini `people/*` ga o'zgartiring.
Shunda sikl `people` katalogidagi fayllar nomlarini,
ularda qanday suffiks borligi yoki yo'qligidan qatʼi nazar, chiqaradi.
Sikl o'zgaruvchisi nomi sifatida `filename` dan foydalaning.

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
      has_code('for', incorrect_msg='`for` ni chaqirdingizmi?'),
      has_code('filename', incorrect_msg='Sikl o‘zgaruvchisi sifatida `filename` dan foydalandingizmi?'),
      has_code('in', incorrect_msg='Fayl turlari ro‘yxatidan oldin `in` dan foydalandingizmi?'),
      has_code('people/\*', incorrect_msg='`people/*` bilan fayllar ro‘yxatini ko‘rsatdingizmi?'),
      has_code(r'people/\*\s*;', incorrect_msg='Fayllar ro‘yxatidan keyin nuqtali vergul qo‘ydingizmi?'),
      has_code(r';\s*do', incorrect_msg='Birinchi nuqtali verguldan keyin `do` dan foydalandingizmi?'),
      has_code('echo', incorrect_msg='`echo` ni chaqirdingizmi?'),
      has_code(r'\$filename', incorrect_msg='`$filename` ni chiqardingizmi?'),
      has_code(r'filename\s*;', incorrect_msg='Sikl tanasidan keyin nuqtali vergul qo‘ydingizmi?'),
      has_code('; done', incorrect_msg='`done` bilan yakunladingizmi?')
    )
  )
)
Ex().success_msg("Sikl ichidagi sikl! Jokersimvollar va sikllar kuchli uyg‘unlikni hosil qiladi.")
```

---

## Bir neçta fayl nomini qanday saqlaşim mumkin?

```yaml
type: MultipleChoiceExercise
key: 153ca10317
xp: 50
```

Fayl nomlari röyxatini saqlaş uçun köpinça özgaruvçiga şablon belgili ifoda qiymat sifatida beriladi.
Masalan,
`datasets` özgaruvçisini quyidagiça belgilasangiz:

```{shell}
datasets=seasonal/*.csv
```

keyinçalik fayl nomlarini quyidagi buyruq bilan körsatişingiz mumkin:

```{shell}
for filename in $datasets; do echo $filename; done
```

Bu kamroq matn terişga va xatolarni kamaytirişga yordam beradi.

<hr>

Agar bu ikki buyruqni boş katalogingizda bajarsangiz,
çiqişda neçta satr körinadi?

```{shell}
files=seasonal/*.csv
for f in $files; do echo $f; done
```

`@possible_answers`
- Heç qaysi: `files` alohida satrda belgilangani uçun ikkinçi satrda qiymatga ega bölmaydi.
- Bitta: "files" sözi.
- Törtta: törttala mavsumiy maʼlumot faylining nomi.

`@hint`
Esda tuting: `X` ning özi şunçaki "X", `$X` esa `X` özgaruvçisining qiymati.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Yo‘q: o‘zgaruvchini ishlatadigan qatorning o‘zida aniqlashingiz shart emas."
err2 = "Yo‘q: bu misolda `files` o‘zgaruvchisi ayni bir qobiqda aniqlanadi va ishlatiladi."
correct3 = "To‘g‘ri. Buyruq `for f in seasonal/*.csv; do echo $f; done` buyrug‘iga teng."
Ex().has_chosen(3, [err1, err2, correct3])
```

---

## Özgaruvçinin nomi va qiymati

```yaml
type: PureMultipleChoiceExercise
key: 4fcfb63c4f
xp: 50
```

Köp uçraydigan xatolardan biri – özgaruvçi nomidan oldin `$` belgisini qöyişni unutib qoldiriş.
Bunday holda
shell özgaruvçinin qiymati örniga
siz kiritgan nomni işlatadi.

Tajribali foydalanuvçilar esa köproq özgaruvçi nomini xato terişadi.
Masalan,
`datasets` özgaruvçisini quyidagiça belgilasangiz:

```{shell}
datasets=seasonal/*.csv
```

söng quyidagini kiritsangiz:

```{shell}
echo $datsets
```

shell heç narsa chiqarmaydi,
çunki `datsets` (ikkinçi "a" harfisiz) belgilanmagan.

<hr>

Agar bu ikki buyruqni uy katalogingizda bajarsangiz,
qanday natija chiqadi?

```{shell}
files=seasonal/*.csv
for f in files; do echo $f; done
```

(Javob berişdan oldin siklning birinçi qismini diqqat bilan öqing.)

`@hint`
Esda tuting: `X` öz holiça "X" sözidir, `$X` esa `X` özgaruvçisining qiymatidir.

`@possible_answers`
- [Bitta qator: "files" sözi.]
- Törtta qator: seasonal katalogidagi törtta maʼlumot faylining nomi.
- Törtta boş qator: `f` özgaruvçisiga qiymat berilmagan.

`@feedback`
- Töğri: siklda `$files` örniga `files` işlatilgan, şuning uçun röyxat "files" sözidan iborat.
- Yöq: siklda `$files` örniga `files` işlatilgan, şuning uçun röyxat `files` kengaytmasidan emas, "files" sözidan iborat.
- Yöq: `f` özgaruvçisi `for` sikli tomonidan avtomatik belgilanadi.

---

## Bitta siklda bir neçta buyruqni qanday işga tuşiraman?

```yaml
type: ConsoleExercise
key: 39b5dcf81a
xp: 100
```

Fayl nomlarini çap etiş xatolarni tuzatişda foydali,
ammo sikllarning asl maqsadi bir neçta fayl ustida işlaşdir.
Bu sikl har bir maʼlumot faylining ikkinçi qatorini çap etadi:

```{shell}
for file in seasonal/*.csv; do head -n 2 $file | tail -n 1; done
```

U siz avval körgan sikllar bilan bir xil tuzilişga ega:
yagona farqi – uning tanasi bitta buyruq örniga ikkita buyruqdan iborat konveyerdir.

`@instructions`
Har bir mavsumiy fayldan 2017-yil iyul oyiga (`2017-07`) oid oxirgi yozuvni çap etadigan sikl yozing. Natija quyidagiga öxşaş bölişi kerak:

```{shell}
grep 2017-07 seasonal/winter.csv | tail -n 1
```

lekin **_har bir_** mavsumiy fayl uçun alohida bölsin. Sikl özgaruvçisi nomi sifatida `file` dan foydalaning va `seasonal/*.csv` fayllar röyxatini siklda işlaşni unutmang (_misoldagi 'seasonal/winter.csv' örniga_).

`@hint`
Sikl tanasi körsatmalarda berilgan grep buyrğidir, faqat `seasonal/winter.csv` örniga `$file` qöyiladi.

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
  has_code('for', incorrect_msg='`for` dan foydalandingizmi?'),
  check_correct(
    has_expr_output(),
    multi(
      has_code('file', incorrect_msg='Sikl o‘zgaruvchisi sifatida `file` dan foydalandingizmi?'),
      has_code('in', incorrect_msg='Fayllar ro‘yxatidan oldin `in` dan foydalandingizmi?'),
      has_code('seasonal/\*', incorrect_msg='`seasonal/*` bilan fayllar ro‘yxatini ko‘rsatdingizmi?'),
      has_code(r'seasonal\/\*\.csv\s*;', incorrect_msg='Fayllar ro‘yxatidan keyin nuqtali vergul qo‘ydingizmi?'),
      has_code(r';\s*do', incorrect_msg='Birinchi nuqtali verguldan keyin `do` dan foydalandingizmi?'),
      has_code('grep', incorrect_msg='`grep` ni chaqirdingizmi?'),
      has_code('2017-07', incorrect_msg='`2017-07` ni qidirdingizmi?'),
      has_code(r'\$file', incorrect_msg='Sikl o‘zgaruvchisining nomi sifatida `$file` dan foydalandingizmi?'),
      has_code(r'file\s*|', incorrect_msg='Ikkinchi buyruqni ulash uchun quvurdan foydalandingizmi?'),
      has_code(r'tail\s*-n\s*1', incorrect_msg='Ikkinchi buyruqda har bir qidiruvning oxirgi yozuvini chiqarish uchun `tail -n 1` dan foydalandingizmi?'),
      has_code('; done', incorrect_msg='Buyruqni `done` bilan yakunladingizmi?')
    )
  )
)

Ex().success_msg("Ajoyib sikl! Joker belgilar va sikllar kuchli uyg‘unlik hosil qiladi.")
```

---

## Nega fayl nomlarida böş joy işlatmaslik kerak?

```yaml
type: PureMultipleChoiceExercise
key: b974b7f45a
xp: 50
```

Grafik fayl menejeridan foydalanganda fayllarga `July 2017.csv` kabi
bir neça sözli nom beriş oson va qulay.
Ammo
shell bilan işlaganda bu muammo tuğdiradi.
Masalan,
`July 2017.csv` faylini `2017 July data.csv` deb qayta nomlamoqçisiz.
Quyidagini kirita olmaysiz:

```{shell}
mv July 2017.csv 2017 July data.csv
```

Çunki shell buni `July`, `2017.csv`, `2017` va `July` (yana bir bor)
deb nomlangan törtta faylni `data.csv` nomli katalogga köçirişga
uriniş deb tuşunadi.
Buning örniga,
shell har bir fayl nomini bitta parametr sifatida qabul qilişi uçun
ularni tirnoq içiga olişingiz kerak:

```{shell}
mv 'July 2017.csv' '2017 July data.csv'
```

<hr>

Agar sizda `current.csv` va `last year.csv` nomli ikkita fayl bölsa
(ikkinçisining nomida böş joy bor)
va siz quyidagini kiritsangiz:

```{shell}
rm current.csv last year.csv
```

nima böladi:

`@hint`
Agar kimdir sizga bu buyruqni körsatsa va siz qanday fayllar borligini bilmasangiz, nima bölişini kutgan bölardingiz?

`@possible_answers`
- Shell xatolik xabarini çiqaradi, çunki `last` va `year.csv` fayllari mavjud emas.
- Shell `current.csv` faylini öçiradi.
- [Yuqoridagi ikkala holat ham yuz beradi.]
- Heç narsa.

`@feedback`
- Ha, lekin bu hammasi emas.
- Ha, lekin bu hammasi emas.
- Töğri. Fayl nomlarini bir tirnoq, `'`, yoki qöş tirnoq, `"`, içiga olişingiz mumkin.
- Afsuski, notöğri.

---

## Bitta siklda bir neçta amalni qanday bajaraman?

```yaml
type: MultipleChoiceExercise
key: f6d0530991
xp: 50
```

Hozirgaça körgan sikllaringizning tanasida faqat bitta buyruq yoki buyruqlar zanjiri bor edi,
ammo sikl istalgança buyruqni öz içiga olişi mumkin.
Shell bir buyruq qayerda tugab, keyingisi qayerda boşlanişini bilişi uçun
ularni nuqtali vergul bilan ajratişingiz kerak:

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

Faraz qiling, oldingi siklda `echo` va `head` buyruqlari orasidagi nuqtali vergulni unutdingiz
va shellʼga quyidagini bajarişni buyurdingiz:

```{shell}
for f in seasonal/*.csv; do echo $f head -n 2 $f | tail -n 1; done
```

Shell nima qiladi?

`@possible_answers`
- Xatolik xabarini çiqaradi.
- Törtta faylning har biri uçun bittadan qator çiqaradi.
- `autumn.csv` (birinçi fayl) uçun bitta qator çiqaradi.
- Har bir faylning oxirgi qatorini çiqaradi.

`@hint`
`echo` natijasini `tail` ga uzatishingiz mumkin.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err1 = "Yo‘q: sikl bajariladi, shunchaki mantiqli biror ish qilmaydi."
correct2 = "Ha: `echo` fayl nomini ikki marta o‘z ichiga olgan bitta qator chiqaradi, `tail` esa uni nusxalaydi."
err3 = "Yo‘q: sikl to‘rtta fayl nomining har biri uchun bir martadan bajariladi."
err4 = "Yo‘q: `tail` uchun kirish ma’lumoti har bir fayl nomi uchun `echo` chiqargan natijadir."
Ex().has_chosen(2, [err1, correct2, err3, err4])
```
