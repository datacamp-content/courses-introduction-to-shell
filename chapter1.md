---
title: Fayl va kataloglar bilan işlaş
description: >-
  Bu bobda Unix shell bilan qisqaça tanişasiz. Uning nega deyarli 50 yildan beri
  qöllanayotgani, sizga tanişroq bölişi mumkin bölgan grafik vositalardan qanday
  farqlanişi, shellʼda qanday harakatlaniş hamda fayl va jildlarni yaratiş,
  özgartiriş va öçirişni örganasiz.
free_preview: true
lessons:
  - nb_of_exercises: 12
    title: Shell iş stoli interfeysidan qanday farq qiladi?
---

## Shell va grafik interfeys qanday farqlanadi?

```yaml
type: PureMultipleChoiceExercise
key: badd717ea4
xp: 50
```

Windows, Linux yoki Mac OS kabi operatsion tizim dasturlarning maxsus turidir.
U kompyuter protsessori, qattiq diski va tarmoq ulanişini boşqaradi,
ammo uning eng muhim vazifasi boşqa dasturlarni işga tuşirişdir.

Odamlar raqamli emasligi uçun
operatsion tizim bilan muloqot qilişda interfeysga muhtoj.
Bugungi kunda eng keng tarqalgan interfeys grafik fayl menejeri bölib,
u bir yoki ikki marta boşilişni fayllarni oçiş va dasturlarni işga tuşiriş buyruqlariga aylantiradi.
Kompyuterlarda grafik displeylar paydo bölişidan oldin esa
odamlar körsatmalarni
**buyruqlar qatori qobIği** deb atalgan dasturga kiritgan.
Har safar buyruq kiritilganda,
qobiq biror dastur yoki dasturlarni işga tuşiradi,
ularning natijasini inson öqiy oladigan şaklda çiqaradi
va keyingi buyruqni qabul qilişga tayyorligini bildiruvçi *taklif belgisi*ni körsatadi.
(Uning nomi kompyuterning "taşqi qobIği" ekani haqidagi tasavvurdan kelib çiqqan.)

Boşiş va sudraş örniga buyruqlarni teriş avvaliga noqulay tuyulişi mumkin,
lekin körganingizdek,
kompyuter bajarişini istagan vazifalarni yozişni boşlaganingizdan söng,
eski buyruqlarni birlaştirib, yangilarini yarata olasiz
va takroriy amallarni
bir neçta tugmani boşiş orqali avtomatlaştira olasiz.

<hr>
Köpçilik foydalanadigan grafik fayl menejeri va buyruqlar qatori qobIği örtasida qanday boğliqlik bor?

`@hint`
Esda tuting, foydalanuvçi operatsion tizim bilan faqat dastur orqali muloqot qila oladi.

`@possible_answers`
- Fayl menejeri fayllarni körib çiqiş va tahrirlaş imkonini beradi, qobiq esa dasturlarni işga tuşiradi.
- Fayl menejeri qobiq asosida qurilgan.
- Qobiq operatsion tizimning bir qismi, fayl menejeri esa alohida dastur.
- [Ikkalasi ham operatsion tizimga buyruq beriş uçun interfeysdir.]

`@feedback`
- Ikkalasi ham fayllarni körib çiqiş, tahrirlaş va dasturlarni işga tuşiriş imkonini beradi.
- Grafik fayl menejerlari ham, shell ham operatsion tizimning bir xil funksiyalariga murojaat qiladi.
- Shell ham, fayl menejeri ham foydalanuvçi buyruqlarini (kiritilgan yoki boşiliş orqali berilgan) operatsion tizimga murojaatlarga aylantiruvçi dasturlardir.
- Töğri! Ikkalasi ham foydalanuvçi buyruqlarini (kiritilgan yoki boşiliş orqali berilgan) operatsion tizimga yuboradi.

---

## Men qayerdaman?

```yaml
type: MultipleChoiceExercise
key: 7c1481dbd3
xp: 50
```

**Fayl tizimi** fayllar va kataloglarni (yoki papkalarni) boşqaradi.
Ularning har biri **mutlaq yöl** bilan belgilanadi.
Bu yöl fayl tizimining **ildiz katalogi**dan unga qanday yetib borişni körsatadi:
`/home/repl` – `home` katalogi içidagi `repl` katalogi,
`/home/repl/course.txt` esa şu katalogdagi `course.txt` fayli,
`/` belgisining özi esa ildiz katalogidir.

Fayl tizimining qayerida ekaningizni biliş uçun
`pwd` buyruğini bajaring
("**p**rint **w**orking **d**irectory" iborasining qisqartmasi).
Bu buyruq **joriy iş katalogingiz**ning mutlaq yölini çiqaradi.
Shell odatda buyruqlarni şu katalogda bajaradi va fayllarni ham şundan izlaydi.

<hr>
`pwd` buyruğini bajaring.
Hozir qayerdasiz?

`@possible_answers`
- `/home`
- `/repl`
- `/home/repl`

`@hint`
Unix tizimlarida odatda barça foydalanuvçilarning uy kataloglari `/home` içida joylaşadi.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "Bu to‘g‘ri yo‘l emas."
correct = "To‘g‘ri — siz `/home/repl` manzilisiz."

Ex().has_chosen(3, [err, err, correct])
```

---

## Fayl va kataloglarni qanday aniqlaş mumkin?

```yaml
type: MultipleChoiceExercise
key: f5b0499835
xp: 50
```

`pwd` qayerda ekaningizni körsatadi.
U yerda nimalar borligini biliş uçun
`ls` buyrüğini yozing (bu "**l**i**s**ting" sözining qisqartmasi) va enter tugmasini bosing.
Özi işlatilganda,
`ls` joriy katalogingiz tarkibini
(`pwd` körsatgan katalogni) röyxatlaydi.
Agar bir neçta fayl nomini qöşsangiz,
`ls` ularni röyxatlaydi,
katalog nomlarini qöşsangiz esa,
ularning tarkibini körsatadi.
Masalan,
`ls /home/repl` boşlanğiç katalogingizda nimalar borligini körsatadi
(odatda u **uy katalogi** deb ataladi).

<hr>
`/home/repl/seasonal` katalogidagi fayllarni röyxatlaş uçun `ls` buyrüğini tegişli argument bilan işlating
(bu katalogda tiş jarrohlik amaliyotlari haqidagi maʼlumotlar sana va fasl böyiça ajratilgan).
Bu fayllardan qaysi biri şol katalogda *yöq*?

`@possible_answers`
- `autumn.csv`
- `fall.csv`
- `spring.csv`
- `winter.csv`

`@hint`
`ls` buyrüğiga yöl bersangiz, u şol yölda nimalar borligini körsatadi.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
err = "Bu fayl `seasonal` katalogida."
correct = "To‘g‘ri — bu fayl *seasonal* katalogida emas."

Ex().has_chosen(2, [err, correct, err, err])
```

---

## Fayl va kataloglarni yana qanday körsatiş mumkin?

```yaml
type: BulletConsoleExercise
key: a766184b59
xp: 100
```

Absolyut yöl geografik kenglik va uzunlikka öxşaydi: qayerda bölişingizdan qatʼi nazar, uning qiymati özgarmaydi. **Nisbiy yöl** esa joylaşuvni siz turgan joydan boşlab körsatadi: bu "şimolga 20 kilometr" deyişga öxşaydi.

Masalan:
- Agar siz `/home/repl` katalogida bölsangiz, **nisbiy** yöl `seasonal` va **absolyut** yöl `/home/repl/seasonal` bir xil katalogni körsatadi. 
- Agar siz `/home/repl/seasonal` katalogida bölsangiz, **nisbiy** yöl `winter.csv` va **absolyut** yöl `/home/repl/seasonal/winter.csv` bir xil faylni körsatadi.

Shell yölning absolyut yoki nisbiy ekanini uning birinçi belgisiga qarab aniqlaşadi: agar yöl `/` bilan boşlansa, u absolyut böлади. Agar `/` bilan *boşlanmasa*, u nisbiy bëladi.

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
Siz `/home/repl` katalogidasiz. Absolyut yöli `/home/repl/course.txt` bëlgan faylni (faqat şu faylni) körsatiş uçun `ls` buyrüğidan **nisbiy yöl** bilan foydalaning.

`@hint`
Joriy joylaşuvingizdan quyi darajada joylaşgan fayl yoki katalogning nisbiy yölini
köpinça uning absolyut yölidan joriy joylaşuvingizning
absolyut yölini ayiriş orqali hosil qilişingiz mumkin.

`@solution`
```{shell}
ls course.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "`ls` buyrug‘ini fayllar ro‘yxatini yaratish uchun ishlatmadingiz."), # to prevent `echo "course.txt"`
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +course.txt", incorrect_msg = "Buyrug‘ingiz to‘g‘ri fayllar ro‘yxatini yaratmadi. `ls` buyrug‘idan so‘ng `/home/repl/course.txt` fayliga nisbiy yo‘lni kiriting.")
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
Siz `/home/repl` katalogidasiz.
`/home/repl/seasonal/summer.csv` faylini (faqat şu faylni) körsatiş uçun
`ls` buyrüğidan **nisbiy** yöl bilan foydalaning.

`@hint`
Nisbiy yöлlar '/' belgisi bilan *boşlanmaydi*.

`@solution`
```{shell}
ls seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "`ls` buyrug‘ini fayllar ro‘yxatini hosil qilish uchun chaqirmadingiz."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +seasonal/summer.csv", incorrect_msg = "Buyrug‘ingiz to‘g‘ri fayllar ro‘yxatini hosil qilmadi. `/home/repl/seasonal/summer.csv` ga nisbiy yo‘lni ko‘rsatib, undan keyin `ls` buyrug‘ini ishlating.")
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
Siz `/home/repl` katalogidasiz.
`/home/repl/people` katalogi tarkibini körsatiş uçun
`ls` buyrüğidan **nisbiy** yöl bilan foydalaning.

`@hint`
Nisbiy yöлlar '/' belgisi bilan boşlanmaydi.

`@solution`
```{shell}
ls people

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/home/repl"),
    has_code("ls", incorrect_msg = "`ls` buyrug‘ini fayllar ro‘yxatini yaratish uchun ishlatmadingiz."), 
    check_correct(
      has_expr_output(strict=True),
      has_code("ls +people", incorrect_msg = "Buyrug‘ingiz to‘g‘ri fayllar ro‘yxatini yaratmadi. `/home/repl/people` ga nisbiy yo‘lni ko‘rsatgan holda `ls` buyrug‘idan foydalaning.")
    )
)
Ex().success_msg("Yaxshi ish. Endi fayllar va kataloglarni ro‘yxatlashni bilganingizdan so‘ng, fayl tizimida qanday harakatlanishingiz mumkinligini ko‘rib chiqamiz!")

```

---

## Boşqa katalogga qanday ötaman?

```yaml
type: BulletConsoleExercise
key: dbdaec5610
xp: 100
```

Fayl brauzerida papkalarni ikki marta bosib biridan boşqasiga ötganingiz kabi,
fayl tizimida `cd` buyrukidan foydalanib ötişingiz mumkin
(bu "change directory", yaʼni "katalogni özgartiriş" degani).

Agar `cd seasonal` deb, söng `pwd` deb yozsangiz,
shell hozir `/home/repl/seasonal` katalogida ekaningizni körsatadi.
Agar keyin `ls` buyrukini yolğiz özini işga tuşirsangiz,
u `/home/repl/seasonal` içidagi fayllarni körsatadi,
çunki siz şu katalogdasiz.
Asosiy katalogingiz `/home/repl` ga qaytmoqçi bölsangiz,
`cd /home/repl` buyrukidan foydalanishingiz mumkin.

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
Siz `/home/repl`/ katalogidasiz.
Nisbiy yoldan foydalanib, `/home/repl/seasonal` katalogiga öting.

`@hint`
Esda tuting, `cd` "change directory" (katalogni özgartiriş) degani va nisbiy yollar '/' belgisi bilan boşlanmaydi.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Agar joriy ish katalogingiz (`pwd` buyrug‘i bilan bilib olishingiz mumkin) `/home/repl` bo‘lsa, `cd seasonal` buyrug‘i bilan `seasonal` papkasiga o‘tishingiz mumkin.")
)

```

***

```yaml
type: ConsoleExercise
key: e69c8eac15
xp: 35
```

`@instructions`
Şu katalogda ekaningizni `pwd` yordamida tekşiring.

`@hint`
Buyruqni kiritgandan söng "enter" yoki "return" tugmasini bosişni unutmang.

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
Katalog içidagilarni köriş uçun `ls` buyrukini yolsiz işlating.

`@hint`
Buyruqdan söng "enter" yoki "return" tugmasini bosişni unutmang.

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
      has_code('ls', incorrect_msg="Buyrug'ingiz to'g'ri chiqishni hosil qilmadi. Joriy jild tarkibini ko'rsatish uchun `ls` buyrug'ini yo'llarsiz ishlatdingizmi?")
    )
)

Ex().success_msg("Ajoyib! Bu quyi jildlarga o'tish haqida edi. Yuqoriga o'tish haqida-chi? Keling, bilib olamiz!")
```

---

## Yuqoridagi katalogga qanday ötaman?

```yaml
type: PureMultipleChoiceExercise
key: 09c717ef76
xp: 50
```

Katalogning **asosiy katalogi** – undan yuqorida joylaşgan katalog.
Masalan, `/home` – `/home/repl` katalogining asosiy katalogi,
`/home/repl` esa `/home/repl/seasonal` katalogining asosiy katalogidir.
Siz `cd` va `ls` kabi buyruqlarda asosiy katalogingizning mutlaq yölini har doim körsatişingiz mumkin.
Lekin
köpinça
`..` maxsus yölidan foydalanasiz.
Bu belgi (orasida böş joy bölmagan ikkita nuqta) "hozirgi katalogimdan yuqoridagi katalog" degan maʼnoni bildiradi.
Agar siz `/home/repl/seasonal` katalogida bölsangiz,
`cd ..` sizni yuqoridagi `/home/repl` katalogiga ötkazadi.
Agar `cd ..` buyrüğini yana bir marta ishlatsangiz,
`/home` katalogiga ötasiz.
Yana bir `cd ..` sizni fayl tizimining eng yuqori qismidagi
*kök katalog* `/` ga ötkazadi.
(`cd` va `..` orasiga böş joy qöyişni unutmang - bu törtta belgili bitta buyruq emas, balki buyruq va yöldir.)

Bitta nuqta, `.`, har doim "joriy katalog" degan maʼnoni bildiradi,\ şuning uçun `ls` va `ls .` bir xil vazifani bajaradi,
ammo `cd .` heç narsani özgartirmaydi
(çunki u sizni ayni paytda turgan katalogingizga ötkazadi).

Yana bir maxsus yöl – `~` (tilda belgisi),
u "uy katalogingiz" degan maʼnoni bildiradi,
masalan, `/home/repl`.
Qayerda bölişingizdan qatʼi nazar,
`ls ~` har doim uy katalogingiz tarkibini körsatadi,
`cd ~` esa sizni uy katalogingizga ötkazadi.

<hr>
Agar siz `/home/repl/seasonal` katalogida bölsangiz,
`cd ~/../.` sizni qayerga ötkazadi?

`@hint`
Yölni bir vaqtda bitta katalog böyiça kuzating.

`@possible_answers`
- `/home/repl`
- [`/home`]
- `/home/repl/seasonal`
- `/` (kök katalog)

`@feedback`
- Yöq, ammo `~` yoki `..` belgilarining har biri sizni u yerga olib boradi.
- Töğri! Yöl 'uy katalogi', 'bir poğona yuqoriga', 'şu yer' degan maʼnoni bildiradi.
- Yöq, ammo `.` belgisining özi buni bajaradi.
- Yöq, yölning oxirgi qismi `..` ("yuqoriga") emas, balki `.` ("şu yer") belgisidir.

---

## Fayllardan qanday nusxa olaman?

```yaml
type: BulletConsoleExercise
key: 832de9e74c
xp: 100
```

Sizga tez-tez fayllardan nusxa oliş,
ularni tartiblaş uçun boşqa kataloglarga köçiriş
yoki nomini özgartiriş kerak böladi.
Buning uçun `cp` buyrüğidan foydalaniladi, bu "copy" sözining qisqartmasi.
Agar `original.txt` mavjud fayl bölsa,
unda:

```{shell}
cp original.txt duplicate.txt
```

buyruği `original.txt` faylidan `duplicate.txt` nomli nusxa yaratadi.
Agar `duplicate.txt` nomli fayl avvaldan mavjud bölsa,
uning ustiga yoziladi.
Agar `cp` buyrüğining oxirgi parametri mavjud katalog bölsa,
quyidagi kabi buyruq:

```{shell}
cp seasonal/autumn.csv seasonal/winter.csv backup
```

*barcha* fayllardan oşa katalogga nusxa oladi.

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
`seasonal/summer.csv` faylidan `backup` katalogiga nusxa oling (u ham `/home/repl` içida),
yangi faylni `summer.bck` deb nomlang.

`@hint`
Yangi faylning nisbiy yölini yaratiş uçun maqsad katalog nomini
va nusxa fayl nomini birlaştiring.

`@solution`
```{shell}
cp seasonal/summer.csv backup/summer.bck

```

`@sct`
```{python}
Ex().check_correct(
    check_file('/home/repl/backup/summer.bck', missing_msg="`summer.bck` `backup` katalogida mavjud emasga o‘xshaydi. `cp` buyrug‘iga ikkita yo‘lni ko‘rsating: mavjud fayl (`seasonal/summer.csv`) va manzil fayli (`backup/summer.bck`)."),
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
Joriy işçi katalogni (`/home/repl`) özgartirmasdan,
`seasonal` katalogidagi `spring.csv` va `summer.csv` fayllaridan `backup` katalogiga nusxa oling.

`@hint`
`cp` buyrüğidan söng nusxa olmoqçi bölgan fayllar nomini,
*keyin* esa nusxalar saqlanadigan katalog nomini yozing.

`@solution`
```{shell}
cp seasonal/spring.csv seasonal/summer.csv backup

```

`@sct`
```{python}
patt = "`%s` fayli `backup` katalogiga nusxalanmaganga o‘xshaydi. `cp` buyrug‘iga ikkita fayl nomi va katalog nomini kiriting."
Ex().multi(
    has_cwd('/home/repl', incorrect_msg="Fayllarni `{{dir}}` katalogida turgan holda nusxalashga ishonch hosil qiling! U yerga qaytish uchun `cd {{dir}}` buyrug‘idan foydalaning."),
    check_file('/home/repl/backup/spring.csv', missing_msg=patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=patt%'summer.csv')
)
Ex().success_msg("Barakalla. Fayllarni nusxalashdan tashqari, ularni bir katalogdan boshqasiga ko‘chira olishimiz ham kerak. Bu haqda keyingi mashqda bilib oling!")
```

---

## Faylni qanday köçiriş mumkin?

```yaml
type: ConsoleExercise
key: 663a083a3c
xp: 100
```

`cp` fayldan nusxa olsa,
`mv` uni bir katalogdan boşqasiga köçiradi.
Bu grafik fayl brauzerida faylni sudrab ötkazişga öxşaydi.
U parametrlarni `cp` kabi qabul qiladi,
şuning uçun:

```{shell}
mv autumn.csv winter.csv ..
```

buyruği `autumn.csv` va `winter.csv` fayllarini joriy işçi katalogdan
bir poğona yuqoridagi asosiy katalogga köçiradi
(çunki `..` har doim joriy joylaşuvingizdan yuqoridagi katalogni bildiradi).

`@instructions`
Siz `/home/repl` katalogidasiz. Unda `seasonal` va `backup` içki kataloglari bor.
Bitta buyruq yordamida `spring.csv` va `summer.csv` fayllarini `seasonal` katalogidan `backup` katalogiga köçiring.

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
backup_patt="`%s` fayli `backup` katalogida yo‘q. `mv` buyrug‘idan to‘g‘ri foydalandingizmi? `mv` buyrug‘iga parametr sifatida ikkita fayl nomi va bitta katalogni kiriting."
seasonal_patt="`%s` fayli hali ham `seasonal` katalogida. Fayllarni `cp` buyrug‘i bilan nusxalash o‘rniga `mv` buyrug‘i bilan ko‘chirganingizga ishonch hosil qiling!"
Ex().multi(
    check_file('/home/repl/backup/spring.csv', missing_msg=backup_patt%'spring.csv'),
    check_file('/home/repl/backup/summer.csv', missing_msg=backup_patt%'summer.csv'),
    check_not(check_file('/home/repl/seasonal/spring.csv'), incorrect_msg=seasonal_patt%'spring.csv'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg=seasonal_patt%'summer.csv')
)
Ex().success_msg("Barakalla, qobiq poyezdini davom ettiraylik!")
```

---

## Fayllar nomini qanday özgartiraman?

```yaml
type: BulletConsoleExercise
key: 001801a652
xp: 100
```

Fayllar nomini özgartiriş uçun ham `mv` dan foydalaniş mumkin. Agar quyidagini bajarsangiz:

```{shell}
mv course.txt old-course.txt
```

joriy işçi katalogdagi `course.txt` fayli `old-course.txt` fayliga "köçiriladi".
Bu fayl menedjerlarining işlaşidan farq qiladi,
ammo köpinça qulay keladi.

Bir ogohlantiriş:
`cp` kabi,
`mv` ham mavjud fayllarni ustidan yozadi.
Masalan,
agar sizda `old-course.txt` nomli fayl mavjud bölsa,
yuqoridagi buyruq uni `course.txt` tarkibi bilan almashtiradi.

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
`seasonal` katalogiga öting.

`@hint`
Esda tuting, `cd` "katalogni özgartiriş" degan maʼnoni anglatadi, nisbiy yöʻllar esa '/' belgisi bilan boşlanmaydi.

`@solution`
```{shell}
cd seasonal

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/home/repl/seasonal'),
  has_code('cd +seasonal', incorrect_msg="Agar joriy ishchi katalogingiz (uni `pwd` buyrug‘i bilan aniqlang) `/home/repl` bo‘lsa, `cd seasonal` buyrug‘i bilan `seasonal` jildiga o‘tishingiz mumkin.")
)
```

***

```yaml
type: ConsoleExercise
key: ed5fe1df23
xp: 35
```

`@instructions`
`winter.csv` faylining nomini `winter.csv.bck` ga özgartiring.

`@hint`
`mv` dan keyin faylning joriy nomini, söngra yangi nomini yozing.

`@solution`
```{shell}
mv winter.csv winter.csv.bck

```

`@sct`
```{python}
hint = " Use `mv` with two arguments: the file you want to rename (`winter.csv`) and the new name for the file (`winter.csv.bck`)."
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    multi(
        check_file('/home/repl/seasonal/winter.csv.bck', missing_msg="Katalogda `winter.csv.bck` fayli topilmadi deb kutgandik." + hint),
        check_not(check_file('/home/repl/seasonal/winter.csv'), incorrect_msg="Katalogda `winter.csv` fayli endi bo‘lmasligi kerak deb kutgandik." + hint)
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
Hammasi töğri bajarilganini tekşiriş uçun `ls` ni işga tuşiring.

`@hint`
Buyruqni işga tuşiriş uçun "enter" yoki "return" tugmasini bosişni unutmang.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    has_expr_output(incorrect_msg="Joriy ish katalogingiz tarkibini roʻyxatlash uchun `ls` buyrugʻidan foydalandingizmi?")
)
Ex().multi(
    has_cwd("/home/repl/seasonal"),
    check_correct(
      has_expr_output(strict=True),
      has_code("ls", incorrect_msg = "Buyrugʻingiz toʻgʻri fayllar roʻyxatini yaratmadi. Joriy ish katalogingiz tarkibini roʻyxatlash uchun argumentlarsiz `ls` buyrugʻidan foydalaning.")
    )
)
Ex().success_msg("Nusxalash, koʻchirish, nomini oʻzgartirish — bularning barchasini oʻzlashtirdingiz! Endi navbat: fayllarni oʻchirishga.")
```

---

## Fayllarni qanday öçiriş mumkin?

```yaml
type: BulletConsoleExercise
key: '2734680614'
xp: 100
```

Biz fayllardan nusxa olişimiz va ularni köçirişimiz mumkin;
ularni öçiriş uçun esa
`rm` dan foydalanamiz,
bu "remove" (öçiriş) sözining qisqartmasi.
`cp` va `mv` kabi,
`rm` ga ham istalgança fayl nomini berişingiz mumkin, masalan:

```{shell}
rm thesis.txt backup/thesis-2017-08.txt
```

ham `thesis.txt`, ham `backup/thesis-2017-08.txt` faylini öçiradi.

`rm` aynan nomida aytilgan işni bajaradi
va buni darhol amalga oşiradi:
grafik fayl boşqaruvçilaridan farqli ölaroq,
shellʼda savat yöq,
şuning uçun yuqoridagi buyruqni kiritsangiz,
dissertatsiyangiz butunlay öçiriladi.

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
Siz `/home/repl` katalogidasiz.
`seasonal` katalogiga öting.

`@hint`
Esda tuting, `cd` "change directory" (katalogni özgartiriş) sözlarining qisqartmasi va nisbiy yöl '/' belgisi bilan boşlanmaydi.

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
`autumn.csv` faylini öçiring.

`@hint`
Esda tuting, `rm` "remove" (öçiriş) sözining qisqartmasi.

`@solution`
```{shell}
rm autumn.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl/seasonal'),
    check_not(check_file('/home/repl/seasonal/autumn.csv'), incorrect_msg="`autumn.csv` fayli hali ham `seasonal` katalogida bo‘lishini kutmagandik. O‘chirmoqchi bo‘lgan faylingiz yo‘lini ko‘rsatib, `rm` buyrug‘idan foydalaning."),
    has_code('rm', incorrect_msg = '`rm` buyrug‘i bilan faylni ko‘chirish o‘rniga o‘chiring.')
)
```

***

```yaml
type: ConsoleExercise
key: 09f2d105cd
xp: 25
```

`@instructions`
Uy katalogingizga qayting.

`@hint`
`cd` buyrüğini yölsiz işlatsangiz, u sizni uy katalogingizga qaytaradi.

`@solution`
```{shell}
cd

```

`@sct`
```{python}
Ex().has_cwd('/home/repl', incorrect_msg="Bosh katalogga qaytish uchun `cd ..` yoki `cd ~` buyrug‘idan foydalaning.")

```

***

```yaml
type: ConsoleExercise
key: 9eaf49744c
xp: 25
```

`@instructions`
Katalogni qayta özgartirmasdan `seasonal/summer.csv` faylini öçiring.

`@hint`
Esda tuting, `rm` "remove" (öçiriş) sözining qisqartmasi.

`@solution`
```{shell}
rm seasonal/summer.csv

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/seasonal/summer.csv'), incorrect_msg="`summer.csv` fayli `seasonal` katalogida hali ham turishini kutmagandik. O‘chirmoqchi bo‘lgan fayl yo‘li bilan `rm` buyrug‘idan foydalaning."),
    has_code('rm', incorrect_msg = 'Faylni ko‘chirish o‘rniga, uni o‘chirish uchun `rm` buyrug‘idan foydalaning.')
)
Ex().success_msg("Ajoyib! Keyingisiga o‘tamiz!")
```

---

## Direktoriyalarni qanday yarataman va öçiraman?

```yaml
type: BulletConsoleExercise
key: 63e8fbd0c2
xp: 100
```

`mv` direktoriyalar bilan fayllar kabi işlaydi:
masalan, uy direktoriyangizda turib `mv seasonal by-season` buyrüğini bajarsangiz,
`mv` buyruği `seasonal` direktoriyasi nomini
`by-season` ga özgartiradi.
Ammo
`rm` boşqaça işlaydi.

Agar `rm` bilan direktoriyani öçirişga urinsangiz,
shell buni bajara olmasligi haqida xatolik xabarini çiqaradi.
Bu asosan fayllar bilan tölgan butun bir direktoriyani
tasodifan öçirib yubormasligingiz uçun kerak.
Buning örniga
`rmdir` deb nomlangan alohida buyruqdan foydalaning.
Xavfsizlik uçun
u faqat böş direktoriyalarda işlaydi,
şuning uçun direktoriyani öçirişdan *oldin* içidagi fayllarni öçirishingiz kerak.
(Tajribali foydalanuvçilar ayni natijaga eririş uçun `rm` buyrüğining `-r` opsiyasidan foydalanadi;
buyruq opsiyalarini keyingi bobda körib chiqamiz.)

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
Boshqa direktoriyaga ötmasdan,
`people` direktoriyasidagi `agarwal.txt` faylini öçiring.

`@hint`
Esda tuting, `rm` "remove" sözining qisqartmasi va nisbiy yöl boşida '/' belgisi bölmaydi.

`@solution`
```{shell}
rm people/agarwal.txt

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(check_file('/home/repl/people/agarwal.txt'), incorrect_msg="`agarwal.txt` endi `/home/repl/people` ichida bo‘lmasligi kerak. `rm` buyrug‘idan to‘g‘ri foydalandingizmi?"),
    has_expr_output(expr = 'ls people', output = '', incorrect_msg = '`people` katalogida hali ham fayllar bor. Agar `agarwal.txt` faylini shunchaki ko‘chirgan yoki yangi fayllar yaratgan bo‘lsangiz, ularning barchasini o‘chiring.')
)
```

***

```yaml
type: ConsoleExercise
key: 661633e531
xp: 25
```

`@instructions`
Endi `people` direktoriyasi böş,
uni bitta buyruq bilan öçiring.

`@hint`
Esda tuting, `rm` faqat fayllar bilan işlaydi.

`@solution`
```{shell}
rmdir people

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    check_not(has_dir('/home/repl/people'),
              incorrect_msg = "Uy katalogingizda endi 'people' katalogi bo‘lmasligi kerak. Uni o‘chirish uchun `rmdir` buyrug‘idan foydalaning!")
)
```

***

```yaml
type: ConsoleExercise
key: 89f7ffc1da
xp: 25
```

`@instructions`
Direktoriya fayl bölmagani uçun
yangi (böş) direktoriya yaratişda
`mkdir directory_name` buyrüğidan foydalanasiz.
Bu buyruq yordamida uy direktoriyangiz içida `yearly` nomli yangi direktoriya yarating.

`@hint`
`mkdir` buyrüğini yaratmoqçi bölgan direktoriyangiz nomi bilan bajaring.

`@solution`
```{shell}
mkdir yearly

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly', msg="Uy katalogingizda `yearly` katalogi mavjud emas. Uni yaratish uchun `mkdir yearly` buyrug‘idan foydalaning!")
)
```

***

```yaml
type: ConsoleExercise
key: 013a5ff2dc
xp: 25
```

`@instructions`
Endi `yearly` yaratildi,
uy direktoriyangizdan çiqmagan *holda*
uning içida `2017` nomli yana bir direktoriya yarating.

`@hint`
Yaratmoqçi bölgan içki direktoriyangiz uçun nisbiy yölnı işlating.

`@solution`
```{shell}
mkdir yearly/2017

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/home/repl'),
    has_dir('/home/repl/yearly/2017',
            msg="'/home/repl/yearly' ichidan '2017' katalogini topib bo‘lmadi. Bu katalogni `yearly/2017` nisbiy yo‘li orqali yaratishingiz mumkin.")
)
Ex().success_msg("Ajoyib! Ushbu bobni uning ba’zi tushunchalarini takrorlaydigan mashq bilan yakunlaymiz!")
```

---

## Yakunlaş

```yaml
type: BulletConsoleExercise
key: b1990e9a42
xp: 100
```

Maʼlumotlarni tahlil qilayotganda közpinça oraliq fayllar yaratasiz.
Ularni uy katalogingizda saqlaş örniga,
`/tmp` katalogiga joylaştirishingiz mumkin.
Bu yerda foydalanuvçilar va dasturlar vaqtinçalik fayllarni saqlaydi.
(Eʼtibor bering, `/tmp` bevosita ildiz katalogi `/` ostida,
uy katalogingiz ostida *emas*.)
Bu yakuniy maşq buni qanday bajarişni körsatadi.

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
`cd` yordamida `/tmp` katalogiga öting.

`@hint`
Esda tuting, `cd` "katalogni özgartiriş" degan maʼnoni anglatadi va mutlaq yöl '/' belgisi bilan boşlanadi.

`@solution`
```{shell}
cd /tmp

```

`@sct`
```{python}
Ex().check_correct(
  has_cwd('/tmp'),
  has_code('cd +/tmp', incorrect_msg = 'Siz noto‘g‘ri katalogdasiz. Katalogni `/tmp` ga o‘zgartirish uchun `cd` dan foydalaning.')
)
```

***

```yaml
type: ConsoleExercise
key: 7e6ada440d
xp: 25
```

`@instructions`
Katalog nomini yoz*masdan*, `/tmp` mazmunini röyxatlang.

`@hint`
Agar `ls` buyruğiga qaysi katalog mazmunini körsatişni aytmasangiz, u joriy katalogingiz mazmunini körsatadi.

`@solution`
```{shell}
ls

```

`@sct`
```{python}
Ex().multi(
    has_cwd("/tmp"),
    has_code("ls", incorrect_msg = "Fayllar roʻyxatini yaratish uchun `ls` buyrugʻini kiritmadingiz."),
    check_correct(
      has_expr_output(strict=True),
      has_code("^\s*ls\s*$", incorrect_msg = "Buyrugʻingiz toʻgʻri fayllar roʻyxatini yaratmadi. `ls` buyrugʻini parametrsiz ishlating.")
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
`/tmp` içida `scratch` nomli yangi katalog yarating.

`@hint`
Kataloglar yaratiş uçun `mkdir` buyrüğidan foydalaning.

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
      has_code('mkdir +scratch', incorrect_msg="'/tmp' ichida 'scratch' katalogi topilmadi. `mkdir` buyrug‘idan to‘g‘ri foydalanayotganingizga ishonch hosil qiling.")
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
`/home/repl/people/agarwal.txt` faylini `/tmp/scratch` katalogiga köçiring.
Uy katalogingiz uçun `~` qisqartmasidan, ikkinçi yöl uçun esa mutlaq yöl örniga nisbiy yöʼldan foydalaning.

`@hint`


`@solution`
```{shell}
mv ~/people/agarwal.txt scratch

```

`@sct`
```{python}
Ex().multi(
    has_cwd('/tmp'),
    check_file('/tmp/scratch/agarwal.txt', missing_msg="'/tmp/scratch' ichidan 'agarwal.txt' topilmadi. Birinchi parametr sifatida `~/people/agarwal.txt`, ikkinchi parametr sifatida `scratch` ni ko‘rsatib, `mv` dan foydalaning.")
)
Ex().success_msg("Bu Shell bilan tanishuv kursining 1-bobini yakunlaydi! Ma’lumotlarni boshqarish haqida ko‘proq bilish uchun keyingi bobga o‘ting!")

```
