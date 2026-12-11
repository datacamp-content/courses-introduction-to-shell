---
title: Vositalarni birlaştiriş
description: >-
  Unix shellʼning haqiqiy kuçi alohida buyruqlarda emas, balki yanği işlarni
  bajariş uçun ularni oson birlaştiriş mumkinligidadir. Bu bobda kerakli
  maʼlumotlarni tanlaş uçun bu imkoniyatdan foydalanishni örganasiz, qiymatlarni
  saralaş va takroriylarini öçiriş buyruqlari bilan tanişasiz.
lessons:
  - nb_of_exercises: 12
    title: Buyruq natijasini faylga qanday saqlasam böladi?
---

## Buyruq natijasini faylda qanday saqlash mumkin?

```yaml
type: ConsoleExercise
key: 07a427d50c
xp: 100
```

Hozirgacha ko'rgan barcha vositalaringiz kirish fayllarini ko'rsatish imkonini beradi.
Ularning aksariyatida chiqish faylini ko'rsatish opsiyasi yo'q, chunki bunga hojat yo'q.
Buning o'rniga,
istalgan buyruq natijasini xohlagan joyingizda saqlash uchun **yo'naltirish** usulidan foydalanishingiz mumkin.
Agar quyidagi buyruqni bajarsangiz:

```{shell}
head -n 5 seasonal/summer.csv
```

yozgi maʼlumotlarning dastlabki 5 ta qatori ekranga chiqariladi.
Agar buning o'rniga quyidagi buyruqni bajarsangiz:

```{shell}
head -n 5 seasonal/summer.csv > top.csv
```

ekranda hech narsa ko'rinmaydi.
Buning o'rniga,
`head` natijasi `top.csv` nomli yangi faylga yoziladi.
Fayl mazmunini `cat` yordamida ko'rishingiz mumkin:

```{shell}
cat top.csv
```

Katta belgisi `>` shellʼga `head` natijasini faylga yo'naltirishni bildiradi.
U `head` buyrug'ining bir qismi emas;
aksincha,
u natija chiqaradigan har qanday shell buyrug'i bilan ishlaydi.

`@instructions`
`seasonal/winter.csv` faylining oxirgi 5 ta qatorini `last.csv` nomli faylda saqlash uchun `tail` va yo'naltirishdan birgalikda foydalaning.

`@hint`
Oxirgi 5 ta qatorni olish uchun `tail -n 5` dan foydalaning.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
tail -n 5 seasonal/winter.csv > last.csv
```

`@sct`
```{python}
patt = "The line `%s` should be in the file `last.csv`, but it isn't. Redirect the output of `tail -n 5 seasonal/winter.csv` to `last.csv` with `>`."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/last.csv').multi(
        check_not(has_code('2017-07-01,incisor'), incorrect_msg='`last.csv` faylida qatorlar juda ko‘p. `tail` bilan `-n 5` bayrog‘idan foydalandingizmi?'),
        has_code('2017-07-17,canine', incorrect_msg=patt%'2017-07-17,canine'),
        has_code('2017-08-13,canine', incorrect_msg=patt%'2017-08-13,canine')
    )
)
Ex().success_msg("Ajoyib! Keling, yana mashq qilamiz!")
```

---

## Buyruq natijasidan kiruvchi maʼlumot sifatida qanday foydalaniş mumkin?

```yaml
type: BulletConsoleExercise
key: f47d337593
xp: 100
```

Aytaylik, siz fayl örtasidagi satrlarni olmoqçisiz.
Aniğroği,
maʼlumotlar fayllarimizdan birining 3–5-satrlarini olmoqçisiz.
Avval `head` yordamida dastlabki 5 ta satrni olib,
natijani faylga yö-naltirişingiz,
söng `tail` yordamida oxirgi 3 ta satrni tanlaşingiz mumkin:

```{shell}
head -n 5 seasonal/winter.csv > top.csv
tail -n 3 top.csv
```

Tekşirib körsak, bular asl faylimizning 3–5-satrlari ekanini köramiz,
çunki ular dastlabki 5 ta satrning oxirgi 3 tasidir.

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
`seasonal/winter.csv` faylidan oxirgi ikkita satrni tanlang
va ularni `bottom.csv` nomli faylga saqlang.

`@hint`
Satrlarni tanlaş uçun `tail` buyrüğidan, uning natijasini yö-naltiriş uçun esa `>` belgisidan foydalaning.

`@solution`
```{shell}
tail -n 2 seasonal/winter.csv > bottom.csv

```

`@sct`
```{python}
patt="`%s` qatori `bottom.csv` faylida bo‘lishi kerak, ammo unda yo‘q. `tail -n 2 seasonal/winter.csv` buyrug‘i chiqishini `>` yordamida `bottom.csv` fayliga yo‘naltiring."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').multi(
        check_not(has_code('2017-08-11,bicuspid'), incorrect_msg = '`bottom.csv` faylida qatorlar juda ko‘p. `tail` bilan `-n 2` bayrog‘idan foydalandingizmi?'),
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
Asl faylning oxiridan ikkinçi satrini oliş uçun
`bottom.csv` faylidan birinçi satrni tanlang.

`@hint`
Kerakli satrni tanlaş uçun `head` buyrüğidan foydalaning.

`@solution`
```{shell}
head -n 1 bottom.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/bottom.csv').has_code('2017-08-11,wisdom', incorrect_msg="`bottom.csv` faylida nimadir noto‘g‘ri. Uni o‘zgartirmaganingizga ishonch hosil qiling!"),
    has_expr_output(strict=True, incorrect_msg="`bottom.csv` faylida `head` buyrug‘idan to‘g‘ri foydalandingizmi? `-n` bayrog‘idan to‘g‘ri foydalaning.")
)

Ex().success_msg("Barakalla. Buyruqlarni birlashtirishning yaxshiroq usullarini bilib olish uchun keyingi mashqqa o‘ting.")
```

---

## Buyruqlarni yaxşiroq qanday birlaştiriş mumkin?

```yaml
type: ConsoleExercise
key: b36aea9a1e
xp: 100
```

Buyruqlarni yönaltiriş orqali birlaştirişning ikkita kamçiligi bor:

1. Köp oraliq fayllar qolib ketadi (masalan, `top.csv`).
2. Yakuniy natijani oladigan buyruqlar tarixning bir neça qatoriga tarqalib ketadi.

Shell har ikkala muammoni birdan hal qiladigan **pipe** deb ataluvçi yana bir vositani taqdim etadi.
Yana bir bor,
avval `head` buyrüğini işga tuşiring:

```{shell}
head -n 5 seasonal/summer.csv
```

`head` çiqişini faylga yönaltiriş örniga,
tik çiziq va fayl nomisiz `tail` buyrüğini qöşing:

```{shell}
head -n 5 seasonal/summer.csv | tail -n 3
```

Pipe belgisi shellʼga çapdagi buyruq çiqişini
öngdagi buyruq uçun kiriş sifatida işlatişni bildiradi.

`@instructions`
Vergul bilan ajratilgan `seasonal/summer.csv` faylining 2-ustunidagi barça tiş nomlarini `cut` yordamida ajrating, söng natijani `grep` buyrüğiga pipe orqali uzating va teskari moslaş yordamida "Tooth" sözi bor sarlavha qatorini çiqarib taşlang. *`cut` va `grep` mos ravişda 2-bobning 8- va 11-maşqlarida batafsil körib çiqilgan.*

`@hint`
- Buyruqning birinchi qismi `cut -d field_delimiter -f column_number filename` şaklida böladi.
- Buyruqning ikkinçi qismi `grep -v thing_to_match` şaklida böladi.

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
    has_expr_output(incorrect_msg = '`cut -d , -f 2 seasonal/summer.csv` buyrug‘i natijasini `|` yordamida `grep -v Tooth` buyrug‘iga uzatdingizmi?'),
    check_not(has_output("Tooth"), incorrect_msg = '`grep` yordamida `"Tooth"` sarlavha qatorini chiqarib tashladingizmi?')
)
Ex().success_msg("Quvurlarni a’lo darajada ishlatdingiz! `|` belgisidan ilk bor foydalanayotgan bo‘lishingiz mumkin, ammo bu, albatta, oxirgisi emas!")
```

---

## Bir neçta buyruqni qanday birlaş tirsam böladi?

```yaml
type: ConsoleExercise
key: b8753881d6
xp: 100
```

Siz istalgan sayıda buyruqni zanjirga birlaştirişingiz mumkin.
Masalan,
quyidagi buyruq:

```{shell}
cut -d , -f 1 seasonal/spring.csv | grep -v Date | head -n 10
```

quyidagilarni bajaradi:

1. bahor maʼlumotlarining birinçi ustunini tanlaydi;
2. "Date" sözi bor sarlavha qatorini olib taşlaydi; va
3. maʼlumotlarning dastlabki 10 qatorini tanlaydi.

`@instructions`
Oldingi maşqda `seasonal/summer.csv` faylining 2-ustunidan barça tiş nomlarini tanlaş uçun quyidagi buyruqdan foydalandingiz:

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

Faqat eng birinçi tiş nomini tanlaş uçun bu buyruqlar zanjiriga `head` buyrüğini qöşing.

`@hint`
Körsatmalardagi koddan nusxa olib joylang, unga pipe qöşing, söng `head` buyrüğini `-n` bayroği bilan çaliring.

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
    has_output('^\s*canine\s*$', incorrect_msg = "`head` buyrug‘i bilan quvur liniyasini kengaytirish uchun `|` belgisidan foydalandingizmi? `-n` bayrog‘ini to‘g‘ri sozlaganingizga ishonch hosil qiling."),
    # by coincidence, tail -n 1 returns the same as head -n 1, so check that head was called
    has_code("head", "`head` buyrug‘i bilan quvur liniyasini kengaytirish uchun `|` belgisidan foydalandingizmi?")
)
Ex().success_msg("Ajoyib zanjirlash! Bir nechta buyruqni zanjir qilib, ma’lumotlarni qayta ishlash uchun kuchli quvur liniyalarini yaratishingiz mumkin.")
```

---

## Fayldagi yozuvlarni qanday sanaş mumkin?

```yaml
type: ConsoleExercise
key: ae6a48d6aa
xp: 100
```

`wc` buyruği (inglizça "word count" qisqartmasi) fayldagi belgilar (**c**haracters), sözlar (**w**ords) va qatorlar (**l**ines) sonini çiqaradi.
Faqat bittasini çiqariş uçun mos ravişda `-c`, `-w` yoki `-l` dan foydalaning.

`@instructions`
`seasonal/spring.csv` faylida 2017-yil iyul oyiga (`2017-07`) tegişli qança yozuv borligini sanang. 
- Buning uçun sananing bir qismi va `grep` yordamida qatorlarni tanlang, söng natijani quvur orqali `wc` buyrüğiga uzatib, qatorlarni sanaş uçun mos bayroqdan foydalaning.

`@hint`
- Sana formatini eslaş uçun `head seasonal/spring.csv` buyrüğidan foydalaning.
- Buyruqning birinçi qismi `grep thing_to_match filename` körinişida böladi.
- Quvur belgisi `|` dan keyin `wc` buyrüğini `-l` bayroği bilan çağiring.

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
      has_code("grep", incorrect_msg = "`grep` buyrug‘ini chaqirdingizmi?"),
      has_code("2017-07", incorrect_msg = "`2017-07` uchun qidirdingizmi?"),
      has_code("seasonal/spring.csv", incorrect_msg = "`seasonal/spring.csv` faylidan qidirdingizmi?"),
      has_code("|", incorrect_msg = "`|` yordamida `wc` buyrug‘iga uzatdingizmi?"),      
      has_code("wc", incorrect_msg = "`wc` buyrug‘ini chaqirdingizmi?"),
      has_code("-l", incorrect_msg = "`-l` bilan satrlarni sanad­ingizmi?")
    )
  )
)
Ex().success_msg("Sinchkovlik bilan sanash! Maʼlumotlaringiz qancha ekanini aniqlash har qanday maʼlumot tahlilidagi ajoyib birinchi qadamdir.")
```

---

## Bir vaqtning özida köp faylni qanday körsataman?

```yaml
type: ConsoleExercise
key: 602d47e70c
xp: 100
```

Aksariyat shell buyruqlariga bir neçta fayl nomini bersangiz, ular barça fayllar bilan işlaydi.
Masalan,
barça mavsumiy maʼlumotlar faylining birinçi ustunini bir vaqtning özida şunday olişingiz mumkin:

```{shell}
cut -d , -f 1 seasonal/winter.csv seasonal/spring.csv seasonal/summer.csv seasonal/autumn.csv
```

Ammo köp fayl nomini qayta-qayta yoziş yaxşi fikr emas:
bu vaqtni oladi,
ertami-keçmi esa biror faylni taşlab ketasiz yoki uning nomini takrorlaysiz.
Işingizni osonlaş uçun
shell fayllar röyxatini bitta ifoda bilan körsatişga yordam beradigan **öryn belgilar**dan foydalaniş imkonini beradi.
Eng köp işlatiladigan öryn belgisi `*` bölib,
u "nol yoki undan ortiq belgiga mos kelsin" degan maʼnoni bildiradi.
Undan foydalanib,
yuqoridagi `cut` buyruğini şunday qisqartirişimiz mumkin:

```{shell}
cut -d , -f 1 seasonal/*
```

yoki:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

`@instructions`
`head` yordamida `seasonal/spring.csv` va `seasonal/summer.csv` fayllarining har biridan dastlabki uç qatorni, jami olti qator maʼlumotni oliş uçun bitta buyruq yozing. Kuzgi yoki qişki maʼlumotlar fayllaridan esa qatorlarni *olmang*.
Fayl nomlarini töliq yoziş örniga öryn belgisidan foydalaning.

`@hint`
- Buyruq şu körinişda böladi: `head -n number_of_lines filename_pattern`.
- Masalan, `a` katalogidagi `b` bilan boşlanuvçi fayllarni `a/b*` yordamida topiş mumkin.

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
    has_expr_output(incorrect_msg = "`seasonal/spring.csv` va `seasonal/summer.csv` fayllarini tanlash uchun `seasonal/s*` dan foydalanishingiz mumkin. `-n` bayrog‘i bilan har bir faylning faqat dastlabki uchta qatorini kiritganingizga ishonch hosil qiling!"),
    check_not(has_output('==> seasonal/autumn.csv <=='), incorrect_msg = "`seasonal/autumn.csv` faylining chiqishini kiritmang. `seasonal/spring.csv` va `seasonal/summer.csv` fayllarini tanlash uchun `seasonal/s*` dan foydalanishingiz mumkin"),
    check_not(has_output('==> seasonal/winter.csv <=='), incorrect_msg = "`seasonal/winter.csv` faylining chiqishini kiritmang. `seasonal/spring.csv` va `seasonal/summer.csv` fayllarini tanlash uchun `seasonal/s*` dan foydalanishingiz mumkin")
)
Ex().success_msg("Ajoyib wildcard ishlatdingiz! Bu katalogingizda yuzlab yoki minglab fayl bo‘lsa, yanada muhim ahamiyat kasb etadi.")
```

---

## Yana qanday maxsus belgilarni işlatsam böladi?

```yaml
type: PureMultipleChoiceExercise
key: f8feeacd8c
xp: 50
```

Shellʼda boşqa maxsus belgilar ham bor,
lekin ular kamroq işlatiladi:

- `?` bitta belgiga mos keladi, şuning uçun `201?.txt` ifodasi `2017.txt` yoki `2018.txt` fayliga mos keladi, ammo `2017-01.txt` fayliga mos kelmaydi.
- `[...]` kvadrat qavs içidagi belgilardan istalgan bittasiga mos keladi, şuning uçun `201[78].txt` ifodasi `2017.txt` yoki `2018.txt` fayliga mos keladi, ammo `2016.txt` fayliga mos kelmaydi.
- `{...}` figurali qavs içida vergul bilan ajratilgan andozalardan istalgan biriga mos keladi, şuning uçun `{*.txt, *.csv}` ifodasi nomi `.txt` yoki `.csv` bilan tugaydigan istalgan faylga mos keladi, ammo nomi `.pdf` bilan tugaydigan fayllarga mos kelmaydi.

<hr/>

Qaysi ifoda `singh.pdf` va `johel.txt` fayllariga mos keladi, ammo `sandhu.pdf` yoki `sandhu.txt` fayllariga *mos kelmaydi*?

`@hint`
Har bir ifodani har bir fayl nomi bilan navbatma-navbat soliştiring.

`@possible_answers`
- `[sj]*.{.pdf, .txt}`
- `{s*.pdf, j*.txt}`
- `[singh,johel]{*.pdf, *.txt}`
- [`{singh.pdf, j*.txt}`]

`@feedback`
- Yöq: `.pdf` va `.txt` fayl nomlari emas.
- Yöq: bu `sandhu.pdf` fayliga ham mos keladi.
- Yöq: kvadrat qavs içidagi ifoda butun sözlarga emas, faqat bitta belgiga mos keladi.
- Toğri!

---

## Matn satrlarini qanday saralaş mumkin?

```yaml
type: ConsoleExercise
key: f06d9e310e
xp: 100
```

Nomidan ham körinib turibdiki,
`sort` maʼlumotlarni tartiblaydi.
Standart holatda u maʼlumotlarni alifbo böyiça ösiş tartibida saralaydi,
ammo `-n` va `-r` bayroqlari yordamida son böyiça saralaş va natija tartibini teskarilaş mumkin,
`-b` esa satr boşidagi boş joylarni eʼtiborga olmaydi,
`-f` esa katta-kiçik harflarni farqlamaydi.
Quvurlarda köpinça keraksiz yozuvlarni çiqariş uçun `grep`,
qolgan yozuvlarni tartiblaş uçun esa `sort` işlatiladi.

`@instructions`
`seasonal/summer.csv` faylining 2-ustunidan barça tiş nomlarini ajratib oliş uçun `cut` va `grep` buyruqlari birgalikda qöllanilganini eslaysizmi?

```
cut -d , -f 2 seasonal/summer.csv | grep -v Tooth
```

Şu usuldan foydalanib, `seasonal/winter.csv` faylidagi (`summer.csv` emas) tiş nomlarini alifbo böyiça kamayiş tartibida saralang. Buning uçun quvurga `sort` bosqiçini qöşing.

`@hint`
Körsatmalardagi buyruqni nusxalab joylang, fayl nomini özgartiring, quvur belgisini qöşing, söng `sort` buyr uğini `-r` bayroği bilan çaqiring.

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
      has_code("cut", incorrect_msg = "`cut` buyrug‘ini chaqirdingizmi?"),
      has_code("-d", incorrect_msg = "`-d` yordamida maydon ajratgichini ko‘rsatdingizmi?"),
      has_code("seasonal/winter.csv", incorrect_msg = "`seasonal/winter.csv` faylidan ma’lumot oldingizmi?"),
      has_code("|", incorrect_msg = "`cut` dan `grep` ga, so‘ng `sort` ga `|` yordamida uzatdingizmi?"),      
      has_code("grep", incorrect_msg = "`grep` buyrug‘ini chaqirdingizmi?"),
      has_code("-v", incorrect_msg = "`-v` yordamida moslikni teskarisiga o‘zgartirdingizmi?"),
      has_code("Tooth", incorrect_msg = "`Tooth` so‘zini qidirdingizmi?"),
      has_code("sort", incorrect_msg = "`sort` buyrug‘ini chaqirdingizmi?"),
      has_code("-r", incorrect_msg = "`-r` yordamida saralash tartibini teskari qildingizmi?")
    )
  )
)
Ex().success_msg("Saralandi! `sort` buyrug‘ining ko‘plab qo‘llanish usullari bor. Masalan, `sort -n` natijasini `head` ga uzatish eng katta qiymatlarni ko‘rsatadi.")
```

---

## Takroriy satrlarni qanday öçiriş mumkin?

```yaml
type: ConsoleExercise
key: ed77aed337
xp: 100
```

`sort` bilan köp işlatiladigan yana bir buyruq – `uniq`.
U takroriy satrlarni öçiradi.
Aniğroği,
faqat *yonma-yon* kelgan takroriy satrlarni öçiradi.
Agar faylda quyidagilar bölsa:

```
2017-07-03
2017-07-03
2017-08-03
2017-08-03
```

`uniq` quyidagilarni çiqaradi:

```
2017-07-03
2017-08-03
```

Ammo faylda quyidagilar bölsa:

```
2017-07-03
2017-08-03
2017-07-03
2017-08-03
```

`uniq` törtta satrning hammasini çiqaradi.
Sababi, `uniq` juda katta fayllar bilan işlaş uçun yaratilgan.
Fayldagi yonma-yon kelmagan takroriy satrlarni öçiriş uçun
u butun faylni xotirada saqlaşi kerak bölar edi
(yoki heç bölmaganda,
şu paytgaça uçragan barça noyob satrlarni).
Faqat yonma-yon takrorlangan satrlarni öçirişda esa
xotirada faqat oxirgi noyob satrni saqlaş kifoya.

`@instructions`
Quyidagilarni bajaradigan buyruqlar zanjirini yozing:

- `seasonal/winter.csv` faylidan ikkinçi ustunni oling,
- natijadan "Tooth" sözini olib taşlang, şunda faqat tiş nomlari körinadi,
- natijani saralang, şunda bir xil tiş nomlari yonma-yon joylaşadi; va
- har bir tiş nomini neça marta uçraşi bilan birga bir martadan körsating.

Zanjirning boşlanişi oldingi maşqdagi bilan bir xil:

```
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth
```

Unga `sort` buyrüğini qöşing va `uniq` hamda `wc` örniga `uniq -c` yordamida noyob satrlarni har biri neça marta uçraşi bilan birga körsating.

`@hint`
Körsatmadagi buyruqdan nusxa olib joylaştiring, natijani bayroqsiz `sort` buyrüğına, söng `-c` bayroği bilan `uniq` buyrüğına uzating.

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
                     incorrect_msg="Quyidagi buyruqdan boshlashingiz kerak: `cut -d , -f 2 seasonal/winter.csv | grep -v Tooth`. Endi uni kengaytiring!"),
            has_code('\|\s+sort', incorrect_msg="Buyruqni `| sort` yordamida kengaytirdingizmi?"),
            has_code('\|\s+uniq', incorrect_msg="Buyruqni `| uniq` yordamida kengaytirdingizmi?"),
            has_code('-c', incorrect_msg="`-c` yordamida hisoblarni kiritdingizmi?")
        )
    )
)
Ex().success_msg("Ajoyib! Quvur bilan shuncha ish qilganimizdan so‘ng, natijani saqlab qo‘ysak yaxshi bo‘lardi, shunday emasmi?")
```

---

## Pipe çiqişini qanday saqlaş mumkin?

```yaml
type: MultipleChoiceExercise
key: 4115aa25b2
xp: 50
```

Shell pipe orqali ulangan buyruqlar ketma-ketligining çiqişini yönaltirişga imkon beradi:

```{shell}
cut -d , -f 2 seasonal/*.csv | grep -v Tooth > teeth-only.txt
```

Lekin `>` pipeline oxirida kelişi kerak:
uni örtada işlatişga urinsak, masalan:

```{shell}
cut -d , -f 2 seasonal/*.csv > teeth-only.txt | grep -v Tooth
```

`cut` buyrüğining barça çiqişi `teeth-only.txt` fayliga yoziladi,
şuning uçun `grep` buyrüğiga heç narsa qolmaydi
va u kiriş maʼlumotini çeksiz kutadi.

<hr>

Agar yönaltirişni quyidagidek pipeline boşiga qöysak, nima böladi?

```{shell}
> result.txt head -n 3 seasonal/winter.csv
```

`@possible_answers`
- [Buyruq çiqişi odatdagidek faylga yönaltiriladi.]
- Shell xato haqida xabar beradi.
- Shell kiriş maʼlumotini çeksiz kutadi.

`@hint`
Buni shellʼda sinab köring.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
Ex().has_chosen(1, ['To‘g‘ri!', 'Yo‘q; qobiq buni aslida bajara oladi.', 'Yo‘q; qobiq buni aslida bajara oladi.'])
```

---

## Işlayotgan dasturni qanday töxtatiş mumkin?

```yaml
type: ConsoleExercise
key: d1694dbdcd
xp: 100
```

Hozirgaça işlatgan buyruq va skriptlaringiz tez bajarildi,
ammo ayrim vazifalar uçun daqiqalar, soatlar yoki hatto kunlar kerak böladi.
Yönaltirişni xato qilib buyruqlar zanjirining örtasiga qöyib,
uning osilib qolişiga ham sabab bölişingiz mumkin.
Agar dastur işlaşda davom etişini istamasangiz,
uni `Ctrl` + `C` tugmalari bilan töxtatişingiz mumkin.
Unix hujjatlarida bu köpinça `^C` deb yoziladi;
ʼeʼtibor bering, 'c' kiçik harf bölişi mumkin.

`@instructions`
Buyruqni:

```{shell}
head
```

argumentlarsiz işga tuşiring (şunda u heç qaçon kelmaydigan kiriş maʼlumotini kutadi)
söng uni `Ctrl` + `C` tugmalarini bosib töxtating.

`@hint`
Şunçaki head deb yozing, Enter tugmasini bosing va işlayotgan dasturni `Ctrl` + `C` bilan töxtating.

`@pre_exercise_code`
```{python}

```

`@solution`
```{shell}
# Simply type head, hit Enter and exit the running program with `Ctrl` + `C`.
```

`@sct`
```{python}
Ex().has_code(r'\s*head\s*', fixed=False, incorrect_msg="`head` dan foydalandingizmi?")
```

---

## Yakunlaş

```yaml
type: BulletConsoleExercise
key: 659d3caa48
xp: 100
```

Yakunida siz
eng qisqa mavsumiy maʼlumotlar faylida neçta yozuv borligini aniqlaş uçun buyruqlar zanjirini tuzasiz.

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
Barça mavsumiy maʼlumotlar fayllaridagi satrlar sonini körsatiş uçun `wc` buyrüğini tegişli parametrlar bilan işlating.
(Fayl nomlarini birma-bir yazmag angiz, joker belgidan foydalaning.)

`@hint`
Faqat satrlar sonini körsatiş uçun `-l`, fayl nomlarini moslaş uçun esa `*` belgisidan foydalaning.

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
      has_code("wc", incorrect_msg = "`wc` ni chaqirdingizmi?"),
      has_code("-l", incorrect_msg = "`-l` yordamida qatorlar sonini sanadizmi?"),
      has_code("seasonal/\*", incorrect_msg = "Barcha `seasonal/*` fayllaridan maʼlumot oldingizmi?")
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
"total" sözi bor satrni olib taşlaş uçun avvalgi buyruqqa pipe orqali yana bir buyruq qöşing.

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
      has_code("wc", incorrect_msg = "`wc` buyrug‘ini chaqirdingizmi?"),
      has_code("-l", incorrect_msg = "`-l` yordamida satrlar sonini hisobladingizmi?"),
      has_code("seasonal/\*", incorrect_msg = "Barcha `seasonal/*` fayllaridan ma’lumot oldingizmi?"),
      has_code("|", incorrect_msg = "`|` yordamida `wc` buyrug‘idan `grep` buyrug‘iga yo‘naltirdingizmi?"),      
      has_code("grep", incorrect_msg = "`grep` buyrug‘ini chaqirdingizmi?"),
      has_code("-v", incorrect_msg = "`-v` yordamida moslikni teskari qildingizmi?"),
      has_code("total", incorrect_msg = "`total` so‘zini qidirdingizmi?")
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
Eng kam satrli faylni topiş uçun buyruqlar zanjiriga `sort -n` va `head -n 1` dan foydalanadigan yana ikki bosqiç qöşing.

`@hint`
- Son böyiça saralaş uçun `sort` buyrüğining `-n` bayroğidan foydalaning.
- Faqat 1 ta satrni qoldiriş uçun `head` buyrüğining `-n` bayroğidan foydalaning.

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
      has_code("wc", incorrect_msg = "`wc` buyrug‘ini chaqirdingizmi?"),
      has_code("-l", incorrect_msg = "`-l` yordamida qatorlar sonini sanadizmi?"),
      has_code("seasonal/\*", incorrect_msg = "Barcha `seasonal/*` fayllaridan ma’lumot oldingizmi?"),
      has_code("|", incorrect_msg = "`|` yordamida `wc` dan `grep` ga, so‘ng `sort` ga va `head` ga yo‘naltirdingizmi?"),      
      has_code("grep", incorrect_msg = "`grep` buyrug‘ini chaqirdingizmi?"),
      has_code("-v", incorrect_msg = "`-v` yordamida moslikni teskarisiga o‘zgartirdingizmi?"),
      has_code("total", incorrect_msg = "`total` so‘zini qidirdingizmi?"),
      has_code("sort", incorrect_msg = "`sort` buyrug‘ini chaqirdingizmi?"),
      has_code("-n", incorrect_msg = "`-n` yordamida saqlanadigan qatorlar sonini ko‘rsatdingizmi?"),
      has_code("1", incorrect_msg = "`-n 1` yordamida saqlash uchun 1 ta qatorni ko‘rsatdingizmi?")
    )
  )
)
Ex().success_msg("Ajoyib! Ma’lum bo‘lishicha, `autumn.csv` eng kam qatorga ega fayl ekan. To‘plamli ishlov berish haqida ko‘proq bilish uchun 4-bobga o‘ting!")

```
