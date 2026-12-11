---
title: Yanği vositalar yaratiş
description: >-
  Buyruqlar tarixi bir neçta tugmani bosib işlarni takrorlaş, kanallar esa
  mavjud buyruqlarni birlaştirib, yanğilarini yaratiş imkonini beradi. Bu bobda
  yana bir qadam ilgari yurib, öz buyruqlaringizni yaratişni örganasiz.
lessons:
  - nb_of_exercises: 9
    title: Faylni qanday tahrirlasam böladi?
---

## Faylni qanday tahrirlasam böladi?

```yaml
type: ConsoleExercise
key: 39eee3cfc0
xp: 100
```

Unixʼda juda köp turli matn muharrirlari bor.
Bu kursda
Nano deb nomlangan oddiy muharrirdan foydalanamiz.
Agar `nano filename` deb yozsangiz,
u `filename` faylini tahrirlaş uçun açadi
(yoki fayl mavjud bölmasa, uni yaratadi).
Strelka tugmalari bilan harakatlanişingiz,
backspace bilan belgilarni öçirişingiz
va control tugmasi kombinatsiyalari bilan boşqa amallarni bajarişingiz mumkin:

- `Ctrl` + `K`: qatorni öçiriş.
- `Ctrl` + `U`: öçirilgan qatorni tiklaş.
- `Ctrl` + `O`: faylni saqlaş ('O' 'output' sözini bildiradi). _Fayl nomini tasdiqlaş uçun Enter tugmasini ham bosişingiz kerak!_
- `Ctrl` + `X`: muharrirdan çiqiş.

`@instructions`
Uy katalogingizda yangi faylni tahrirlaş uçun `nano names.txt` buyrüğini işga tuşiring
va quyidagi tört qatorni kiriting:

```
Lovelace
Hopper
Johnson
Wilson
```

Yozganlaringizni saqlaş uçun
faylni saqlaydigan `Ctrl` + `O` tugmalarini,
söng fayl nomini tasdiqlaş uçun Enter tugmasini,
keyin muharrirdan çiqiş uçun `Ctrl` + `X` tugmalarini bosing.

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
patt = "`%s` qatorini `names.txt` fayliga kiritdingizmi? Faylni yangilash uchun `nano names.txt` buyrug‘ini yana ishlating. Saqlash uchun `Ctrl` + `O` tugmalarini, chiqish uchun esa `Ctrl` + `X` tugmalarini bosing."
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/names.txt').multi(
        has_code(r'Lovelace', incorrect_msg=patt%'Lovelace'),
        has_code(r'Hopper', incorrect_msg=patt%'Hopper'),
        has_code(r'Johnson', incorrect_msg=patt%'Johnson'),
        has_code(r'Wilson', incorrect_msg=patt%'Wilson')
    )
)
Ex().success_msg("Barakalla! Keyingisiga o‘ting!")
```

---

## Hozirgina bajargan işimni qanday saqlayman?

```yaml
type: BulletConsoleExercise
key: 80c3532985
xp: 100
```

Murakkab tahlil qilayotganingizda,
k yö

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
`seasonal/spring.csv` va `seasonal/summer.csv` fayllaridan uy jildingizga nusxa köçiring.

`@hint`
Nusxalaş uçun `cp` buyrugʼidan, uy jildingiz yolining qisqa ifodasi sifatida `~` belgisidan foydalaning.

`@solution`
```{shell}
cp seasonal/s* ~

```

`@sct`
```{python}
msg="Kerakli fayllarni uy katalogingizga nusxalash uchun `cp seasonal/s* ~` buyrug‘idan foydalandingizmi?"
Ex().multi(
    has_cwd('/home/repl'),
    check_file('/home/repl/spring.csv', missing_msg=msg).\
        has_code(r'2017-01-25,wisdom', incorrect_msg=msg),
    check_file('/home/repl/summer.csv', missing_msg=msg).\
        has_code(r'2017-01-11,canine', incorrect_msg=msg)
)
Ex().success_msg("Ajoyib qaydlar! Biror buyruqni noto‘g‘ri yozgan bo‘lsangiz, saqlashlar tarixini keyin tozalash uchun har doim `nano` buyrug‘idan foydalanishingiz mumkin.")
```

***

```yaml
type: ConsoleExercise
key: 09a432e4df
xp: 35
```

`@instructions`
`grep` buyrugʼida `-h` flagidan (fayl nomlarini çap etmaslik uçun)
va `-v Tooth` ifodasidan (sarlavha qatoriga mos *kelmaydigan* qatorlarni tanlaş uçun)
foydalanib, `spring.csv` va `summer.csv` fayllaridagi yozuvlarni şu tartibda tanlang
va natijani `temp.csv` fayliga yönaltiring.

`@hint`
Flaglarni fayl nomlaridan oldin yozing.

`@solution`
```{shell}
grep -h -v Tooth spring.csv summer.csv > temp.csv

```

`@sct`
```{python}
msg1 = "`grep` buyrug'i chiqishini `>` yordamida `temp.csv` fayliga yo'naltirganingizga ishonch hosil qiling!"
msg2 = "`temp.csv` faylini to'ldirish uchun `grep -h -v ___ ___ ___` buyrug'idan foydalandingizmi (bo'sh joylarni to'ldiring)?"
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
`history` natijasini pipe orqali `tail -n 3` buyrugʼiga uzating
va oxirgi uçta buyruqni faylga saqlaş uçun
natijani `steps.txt` fayliga yönaltiring.
(Ikkita emas, uçta buyruqni saqlaş kerak,
çunki röyxatda `history` buyrugʼining özi ham böladi.)

`@hint`
`>` bilan yönaltiriş pipe orqali boğlangan buyruqlar ketma-ketligining oxirida kelişini unutmang.

`@solution`
```{shell}
history | tail -n 3 > steps.txt

```

`@sct`
```{python}
msg1="Buyrug‘ingiz chiqishini `steps.txt` fayliga yo‘naltirganingizga ishonch hosil qiling."
msg2="`steps.txt` faylini to‘ldirish uchun `history | tail ___ ___` buyrug‘idan foydalandingizmi (bo‘sh joylarni to‘ldiring)?"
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
Ex().success_msg("Barakalla! Keling, mashqni biroz qiyinlashtiramiz!")
```

---

## Buyruqlarni keyin qayta işga tuşiriş uçun qanday saqlayman?

```yaml
type: BulletConsoleExercise
key: 4507a0dbd8
xp: 100
```

Şu paytgaça shell bilan interaktiv işlab keldingiz.
Lekin kiritgan buyruqlaringiz şunçaki matn bölgani uçun
ularni fayllarda saqlab, shell yordamida qayta-qayta işga tuşirişingiz mumkin.
Bu qulay imkoniyatni örganişni boşlaş uçun
quyidagi buyruqni `headers.sh` nomli faylga yozing:

```{shell}
head -n 1 seasonal/*.csv
```

Bu buyruq `seasonal` katalogidagi har bir CSV faylning birinçi satrini ajratib oladi.
Faylni yaratganingizdan söng,
uni quyidagini kiritib işga tuşirişingiz mumkin:

```{shell}
bash headers.sh
```

Bu shellʼga (yaʼni `bash` nomli dasturga)
`headers.sh` faylidagi buyruqlarni bajarişni aytadi.
Natija buyruqlarni töğridan töğri işga tuşirgandagi bilan bir xil bóladi.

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
`nano dates.sh` yordamida `dates.sh` nomli fayl yarating
va unga quyidagi buyruqni yozing:

```{shell}
cut -d , -f 1 seasonal/*.csv
```

Bu buyruq `seasonal` katalogidagi barça CSV fayllarning birinçi ustunini ajratib oladi.

`@hint`
Körsatilgan buyruqlarni faylga ortiqça boş satr va boşliqlarsiz yozing.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/dates.sh ~

```

`@sct`
```{python}
msg = "`cut -d , -f 1 seasonal/*.csv` qatorini `dates.sh` fayliga kiritdingizmi? Faylingizni yangilash uchun `nano dates.sh` buyrug‘ini yana ishlating. Saqlash uchun `Ctrl` + `O` tugmalarini, chiqish uchun esa `Ctrl` + `X` tugmalarini bosing."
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
`dates.sh` faylini `bash` yordamida işga tuşiring.

`@hint`
Faylni işga tuşiriş uçun `bash filename` dan foydalaning.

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
      has_code("bash", incorrect_msg = '`bash` buyrug‘ini chaqirdingizmi?'),
      has_code("dates.sh", incorrect_msg = '`dates.sh` faylini ko‘rsatdingizmi?')
    )
  )
)
```

---

## Kanallardan qanday qayta foydalanaman?

```yaml
type: BulletConsoleExercise
key: da13667750
xp: 100
```

Shell buyruqlari yozilgan fayl ***shell skripti**
yoki qisqaça "skript" deb ataladi. Skript nomi `.sh` bilan tugamasa ham böladi,
ammo qaysi fayllar skript ekanini ajratişingiz uçun
bu darsda şu qoidadan foydalanamiz.

Skriptlarda kanallar ham bölişi mumkin.
Masalan,
agar `all-dates.sh` faylida şu qator bölsa:

```{shell}
cut -d , -f 1 seasonal/*.csv | grep -v Date | sort | uniq
```

u holda:

```{shell}
bash all-dates.sh > dates.out
```

buyruği mavsumiy maʼlumot fayllaridagi takrorlanmas sanalarni ajratib oladi
va `dates.out` fayliga saqlaydi.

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
Uy katalogingizda siz uçun `teeth.sh` fayli tayyorlangan, ammo unda ayrim qisimlar boş qoldirilgan.
Nano yordamida faylni tahrirlang va ikkita `____` örin tutkiçini
`seasonal/*.csv` va `-c` bilan almashtiring. Natijada skript `seasonal` katalogidagi
CSV fayllarda har bir tiş nomi neça marta uçraşini çiqaradi.

`@hint`
Faylni tahrirlaş uçun `nano teeth.sh` buyrüğidan foydalaning.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/teeth.sh ~

```

`@sct`
```{python}
msg="`teeth.sh` faylidagi buyruq `cut -d , -f 2 seasonal/*.csv | grep -v Tooth | sort | uniq -c` ko‘rinishida bo‘lishi uchun bo‘sh joylarni to‘g‘ri almashtirdingizmi? Kerakli o‘zgartirishlarni kiritish uchun `nano teeth.sh` buyrug‘ini yana ishlating."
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
`teeth.sh` skriptini `bash` yordamida işga tuşiring va `>` yordamida natijani `teeth.out` fayliga yönaltiring.

`@hint`
Unutmang, `> teeth.out` natija çiqaradigan buyruqdan *keyin* kelişi kerak.

`@solution`
```{shell}
# We need to use 'cp' below to satisfy our automated tests.
# You should only use the last line that runs 'bash'.
cp /solutions/teeth.sh .
bash teeth.sh > teeth.out

```

`@sct`
```{python}
msg="`bash teeth.sh` buyrug‘i natijasini `>` yordamida `teeth.out` fayliga to‘g‘ri yo‘naltirdingizmi?"
Ex().multi(
  has_cwd('/home/repl'),
  check_correct(
    check_file('/home/repl/teeth.out').multi(
      has_code(r'31 canine', incorrect_msg=msg),
      has_code(r'17 wisdom', incorrect_msg=msg)
    ),
    multi(
      has_code("bash", incorrect_msg = '`bash` buyrug‘ini chaqirdingizmi?'),
      has_code("bash\s+teeth.sh", incorrect_msg = '`teeth.sh` faylini ishga tushirdingizmi?'),
      has_code(">\s+teeth.out", incorrect_msg = '`teeth.out` fayliga yo‘naltirdingizmi?')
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
Natijalarni tekşiriş uçun `cat teeth.out` buyrüğini bajaring.

`@hint`
Unutmang, fayl nomining dastlabki bir neçta harfini yozib, uni avtomatik toldiriş uçun tab tugmasini bosişingiz mumkin.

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
      has_code("cat", incorrect_msg = '`cat` buyrug‘ini chaqirdingizmi?'),
      has_code("teeth.out", incorrect_msg = '`teeth.out` faylini ko‘rsatdingizmi?')
    )
  )
)
Ex().success_msg("Ajoyib! Avvaliga bularning barchasi sun’iydek tuyulishi mumkin, ammo ish jarayoningizning ayrim qismlarini bosqichma-bosqich avtomatlashtirishingiz juda foydali. Bu data olimi sifatida sizga juda qo‘l keladi!")
```

---

## Skriptlarga fayl nomlarini qanday uzataman?

```yaml
type: BulletConsoleExercise
key: c2623b9c14
xp: 100
```

Muayyan fayllarni qayta işlaydigan skript bajargan işlaringizni qayd etiş uçun foydali, ammo istalgan fayllarni qayta işlaydigan skript yanada foydaliroq.
Buning uçun
`$@` maxsus ifodasidan (dollar belgisidan keyin darhol at belgisi keladi)
"skriptga uzatilgan barça buyruq satri parametrları" maʼnosida foydalanişingiz mumkin.

Masalan, agar `unique-lines.sh` skriptida `sort $@ | uniq` bölsa, quyidagini işga tuşirganingizda:

```{shell}
bash unique-lines.sh seasonal/summer.csv
```

shell `$@` ifodasini `seasonal/summer.csv` bilan almashtiradi va bitta faylni qayta işlaydi. Agar quyidagini işga tuşirsangiz:

```{shell}
bash unique-lines.sh seasonal/summer.csv seasonal/autumn.csv
```

ikkita maʼlumot fayli qayta işlanadi va hokazo.

_Eslatma: Nanoʼda yozganlaringizni saqlaş uçun `Ctrl` + `O` tuğmalarini bosing, söng fayl nomini tasdiqlaş uçun Enterʼni va muharrirdan çiqiş uçun `Ctrl` + `X` tuğmalarini bosing._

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
Nano yordamida `count-records.sh` skriptini tahrirlang va ikkita `____` örnini
mos ravişda `$@` va `-l` (_harf_) bilan töldiring. Skript bir yoki bir neçta fayldagi satrlar sonini,
har birining birinçi satrini hisobga olmasdan hisoblasi n.

`@hint`
* Faylni tahrirlaş uçun `nano count-records.sh` buyrüğidan foydalaning.
* Bir raqamini emas, `-l` _harfini_ kiritganingizga işonç hosil qiling.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/count-records.sh ~

```

`@sct`
```{python}
msg="Bo‘sh joylarni to‘g‘ri almashtirdingizmi, shunda `count-records.sh` faylidagi buyruq `tail -q -n +2 $@ | wc -l` ko‘rinishida bo‘ladi? Kerakli o‘zgarishlarni kiritish uchun `nano count-records.sh` buyrug‘ini yana ishga tushiring."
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
`count-records.sh` skriptini `seasonal/*.csv` fayllari uçun işga tuşiring
va `>` yordamida çıqişni `num-records.out` fayliga yönaltiring.

`@hint`
Çıkişni yönaltiriş uçun `>` belgisidan foydalaning.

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
      has_code("bash", incorrect_msg = '`bash` buyrug‘ini chaqirdingizmi?'),
      has_code("bash\s+count-records.sh", incorrect_msg = '`count-records.sh` faylini ishga tushirdingizmi?'),
      has_code("seasonal/\*", incorrect_msg = 'Qayta ishlanadigan fayllarni `seasonal/*` orqali ko‘rsatdingizmi?'),
      has_code(">\s+num-records.out", incorrect_msg = '`num-records.out` fayliga yo‘naltirdingizmi?')
    )
  )
)
Ex().success_msg("Juda yaxshi ish! Shell bo‘yicha mahoratingiz tobora oshib bormoqda!")
```

---

## Bitta argumentni qanday qayta işlaş mumkin?

```yaml
type: PureMultipleChoiceExercise
key: 4092cb4cda
xp: 50
```

Shell `$@` dan taşqari,
muayyan buyruq qatori parametrlariga murojaat qiliş uçun `$1`, `$2` va hokazolardan foydalanış imkonini beradi.
Bundan foydalanib, shell buyruqlariga qaraganda soddaroq yoki qulayroq buyruqlar yozişingiz mumkin.
Masalan,
CSV fayldan bitta ustunni tanlaydigan `column.sh` nomli skript yaratişingiz mumkin.
Bunda foydalanuvçi birinçi parametr sifatida fayl nomini, ikkinçisi sifatida esa ustunni kiritadi:

```{shell}
cut -d , -f $2 $1
```

Söng uni quyidagiça işgа tuşiriş mumkin:

```{shell}
bash column.sh seasonal/autumn.csv 1
```

Eʼtibor bering, skript ikki parametrdan teskari tartibda foydalanadi.

<hr>

`get-field.sh` skripti fayl nomini,
tanlanadigan qator raqamini,
tanlanadigan ustun raqamini qabul qilib,
CSV fayldan faqat şu maydonni çiqarişы kerak.
Masalan:

```
bash get-field.sh seasonal/summer.csv 4 2
```

buyruği `seasonal/summer.csv` faylining 4-qatoridan ikkinçi maydonni tanlaşi kerak.
Buni bajariş uçun quyidagi buyruqlardan qaysi birini `get-field.sh` skriptiga joylaş kerak?

`@hint`
Buyruq qatori parametrlari çopdan öngga qarab raqamlanadi.

`@possible_answers`
- `head -n $1 $2 | tail -n 1 | cut -d , -f $3`
- [`head -n $2 $1 | tail -n 1 | cut -d , -f $3`]
- `head -n $3 $1 | tail -n 1 | cut -d , -f $2`
- `head -n $2 $3 | tail -n 1 | cut -d , -f $1`

`@feedback`
- Yöq: bunda `head` tanlaydigan qatorlar soni sifatida fayl nomidan foydalanilmoqçi bölinadi.
- Töğri!
- Yöq: bunda ustun raqamidan qator raqami sifatida va aksinça foydalanilmoqçi bölinadi.
- Yöq: bunda maydon raqamidan fayl nomi sifatida va aksinça foydalaniladi.

---

## Bitta shell skripti qanday qilib köp iş bajaradi?

```yaml
type: TabConsoleExercise
key: 846bc70e9d
xp: 100
```

Hozirgacha shell skriptlarimizda bitta buyruq yoki buyruqlar zanjiri bor edi, ammo skript bir neça qator buyruqlardan iborat bölişi mumkin. Masalan, maʼlumot fayllaringizning eng qısqasi va eng uzunida neçta yozuv borligini, yaʼni maʼlumotlar töplamlari uzunliklari oralığını körsatadigan skript yaratişingiz mumkin.

Nanoʼda nusxa köçiriş va joylaş uçun kerakli qatorga öting, uni kesib oliş uçun `CTRL` + `K` ni, söng ikki nusxasini joylaş uçun `CTRL` + `U` ni ikki marta bosing.

_Eslatib ötamiz, Nanoʼda yozganlaringizni saqlaş uçun faylni yozişga `Ctrl` + `O` ni, fayl nomini tasdiqlaşga Enter tugmasini, söng muharrirdan çiqişga `Ctrl` + `X` ni bosing._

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
Nano yordamida `range.sh` skriptini tahrirlang
va ikkita `____` örin töldirgichini
`$@` va `-v` bilan almaştiring.
Natijada buyruq satrida berilgan barça fayllarning nomi va qatorlar soni röyxati çiqsin,
lekin barça fayllardagi qatorlarning umumiy soni körsatil*masin*.
(Fayllardagi ustun sarlavhasi qatorlarini ayirişga urinmang.)

`@hint`
Buyruq satrida berilgan barça fayllardagi qatorlarni sanaş uçun `wc -l $@` dan foydalaning.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-1.sh range.sh

```

`@sct`
```{python}
msg="`range.sh` faylidagi buyruq `wc -l $@ | grep -v total` ko‘rinishida bo‘lishi uchun bo‘sh joylarni to‘g‘ri to‘ldirdingizmi? Kerakli o‘zgarishlarni kiritish uchun `nano range.sh` buyrug‘ini yana bajaring."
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
Skriptga berilgan eng qısqa faylning nomi va qatorlar sonini körsatiş uçun
Nano yordamida `range.sh` dagi buyruqlar zanjiriga
yana `sort -n` va `head -n 1` buyruqlarini şu tartibda qöşing.

`@hint`


`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-2.sh range.sh

```

`@sct`
```{python}
msg="`range.sh` fayliga `sort -n` va `head -n 1` buyruqlarini pipe orqali qo‘shdingizmi? Kerakli o‘zgarishlarni kiritish uchun `nano range.sh` buyrug‘ini yana ishlating."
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
Nano yordamida `range.sh` ga ikkinçi qatorni qöşing. U katalogdagi eng qısqa fayl *bilan birga*
*eng uzun* faylning ham nomi va yozuvlar sonini chiqarsin.
Bu qator avval yozgan qatoringizning nusxasi bölsin,
ammo `sort -n` örniga `sort -n -r` işlatilsin.

`@hint`
Birinçi qatordan nusxa oling va saralaş tartibini özgartiring.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/range-3.sh range.sh

```

`@sct`
```{python}
msg1="`range.sh` faylidagi birinchi qatorni saqlab qoling: `wc -l $@ | grep -v total | sort -n | head -n 1`"
msg2="`range.sh` faylidagi birinchi qatorni nusxalab, ozgina o‘zgartirdingizmi? `sort -n` o‘rniga `sort -n -r`!"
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
Skriptni `seasonal` katalogidagi fayllarda işga tuşiring.
Barça fayllarni tanlaş uçun `seasonal/*.csv` dan foydalaning
va natijani `>` yordamida
uy katalogingizdagi `range.out` nomli faylga yönaltiring.

`@hint`
Skriptni işga tuşiriş uçun `bash range.sh` dan, fayllarni körsatiş uçun `seasonal/*.csv` dan va natijani yönaltiriş uçun `> range.out` dan foydalaning.

`@solution`
```{shell}
bash range.sh seasonal/*.csv > range.out

```

`@sct`
```{python}
msg="`bash range.sh seasonal/*.csv` buyrug‘i natijasini `>` yordamida `range.out` fayliga to‘g‘ri yo‘naltirdingizmi?"
Ex().multi(
has_cwd('/home/repl'),
multi(
has_code("bash", incorrect_msg = '`bash` buyrug‘ini chaqirdingizmi?'),
has_code("bash\s+range.sh", incorrect_msg = '`range.sh` faylini ishga tushirdingizmi?'),
has_code("seasonal/\*", incorrect_msg = 'Qayta ishlanadigan fayllarni `seasonal/*` orqali ko‘rsatdingizmi?'),
has_code(">\s+range.out", incorrect_msg = '`range.out` fayliga yo‘naltirdingizmi?')
)
)

Ex().success_msg("Ishlaringiz yaxshi ketmoqda. Sikllarni yozishni o‘rganish uchun keyingi mashqqa o‘ting!")
```

---

## Shell skriptida sikllarni qanday yoziş mumkin?

```yaml
type: BulletConsoleExercise
key: 6be8ca6009
xp: 100
```

Shell skriptlarida sikllardan ham foydalanasiz. Ularni nuqtali vergul bilan bir qatorda yozişingiz yoki öqiş oson bölişi uçun nuqtali vergulsiz alohida qatorlarga bölişingiz mumkin:

```{shell}
# Print the first and last data records of each file.
for filename in $@
do
    head -n 2 $filename | tail -n 1
    tail -n 1 $filename
done
```

(Sikl içidagi buyruqlarni içkaridan yoziş şart emas, lekin bu kodni tuşunarlıroq qiladi.)

Skriptning birinçi qatori uning vazifasini tuşuntiruvçi **izoh**dir. Izohlar `#` belgisi bilan boşlanadi va qator oxirigaça davom etadi. Har bir skriptga şu kabi qisqa izohlar qöysangiz, keyinçalik özingizga rahmat aytasiz.

_Eslatma: Nano'da yozganlaringizni saqlaş uçun `Ctrl` + `O` tugmalarini bosing, söng fayl nomini tasdiqlaş uçun Enter tugmasini, muharrirdan çiqiş uçun esa `Ctrl` + `X` tugmalarini bosing._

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
`date-range.sh` skriptidagi boş joylarni
`$filename` (ikki marta), `head` va `tail` bilan töldiring.
Skript bir yoki bir neçta fayldagi birinçi va oxirgi sanani çiqarsin.

`@hint`
Sikl özgaruvçisining joriy qiymatini oliş uçun `$filename` dan foydalaning.

`@solution`
```{shell}
# This solution uses `cp` instead of `nano`
# because our automated tests can't edit files interactively.
cp /solutions/date-range.sh date-range.sh

```

`@sct`
```{python}
msgpatt="`date-range.sh` faylida sikldagi %s qatorini `%s` qilib o‘zgartirdingizmi? O‘zgartirish kiritish uchun `nano date-range.sh` buyrug‘idan foydalaning."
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
Mavsumiy maʼlumotlarga oid törtala fayl uçun `date-range.sh` skriptini işga tuşiring.
Fayl nomlarini tanlaş uçun `seasonal/*.csv` ifodasidan foydalaning.

`@hint`
Niqob ifodasi katalog nomi bilan boşlanişi kerak.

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
      has_code("bash", incorrect_msg = '`bash` buyrug‘ini chaqirdingizmi?'),
      has_code("bash\s+date-range.sh", incorrect_msg = '`date-range.sh` faylini ishga tushirdingizmi?'),
      has_code("seasonal/\*", incorrect_msg = 'Qayta ishlanadigan fayllarni `seasonal/*` bilan ko‘rsatdingizmi?')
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
Mavsumiy maʼlumotlarga oid törtala fayl uçun `date-range.sh` skriptini işga tuşiring, fayllarni `seasonal/*.csv` yordamida tanlang
va natijani `sort` buyrüğiga uzating. Şunda skriptlaringizdan Unixʼning ichki buyruqlari kabi foydalaniş mumkinligini körasiz.

`@hint`
Avval foydalangan niqob ifodasini işlating.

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
      has_code("bash", incorrect_msg = '`bash` buyrug‘ini ishlatdingizmi?'),
      has_code("bash\s+date-range.sh", incorrect_msg = '`date-range.sh` faylini ishga tushirdingizmi?'),
      has_code("seasonal/\*", incorrect_msg = 'Qayta ishlanadigan fayllarni `seasonal/*` yordamida ko‘rsatdingizmi?'),
      has_code("|", incorrect_msg = 'Skript chiqishini `sort` buyrug‘iga uzatdingizmi?'),
      has_code("sort", incorrect_msg = '`sort` buyrug‘ini ishlatdingizmi?')
    )
  )
)
Ex().success_msg("Ajoyib! O‘rganganlarimizning barchasini birgalikda qo‘llash mumkinligini ko‘ring.")
```

---

## Fayl nomlarini bermasam, nima böladi?

```yaml
type: MultipleChoiceExercise
key: 8a162c4d54
xp: 50
```

Shell skriptlarida (va interaktiv buyruqlarda) fayl nomlarini notöğri joyga yoziş keng tarqalgan xatodir.
Agar quyidagini yozsangiz:

```{shell}
tail -n 3
```

`tail` buyruğiga fayl nomi berilmagani uçun,
u klaviaturadan kiriş maʼlumotlarini kutişni boşlaydi.
Demak, agar quyidagini yozsangiz:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

`tail` buyruği `somefile.txt` faylining oxirgi uç qatorini çiqaradi,
ammo `head` klaviaturadan kiriş maʼlumotlarini çeksiz kutadi,
çunki unga fayl nomi berilmagan va quvurda undan oldin hech narsa yöq.

<hr>

Faraz qiling, siz tasodifan quyidagini yozdingiz:

```{shell}
head -n 5 | tail -n 3 somefile.txt
```

Keyin nima qilişingiz kerak?

`@possible_answers`
- `head` vaqt tuğab töxtagunça 10 soniya kuting.
- `head` buyruğiga kiriş maʼlumoti beriş uçun `somefile.txt` deb yozing va Enter tugmasini bosing.
- Işlayotgan `head` dasturini töxtatiş uçun `Ctrl` + `C` tugmalarini bosing.

`@hint`
Agar `head` buyruğiga fayl nomi berilmasa va undan oldin hech narsa kelmasa, u nima qiladi?

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
a1 = 'Yo‘q, buyruqlar uchun vaqt chegarasi belgilanmaydi.'
a2 = 'Yo‘q, bu `head` buyrug‘iga qayta ishlash uchun `somefile.txt` matnini beradi, lekin keyin u yana ko‘proq kiritiladigan ma’lumotni kutib, to‘xtab qoladi.'
a3 = "Ha! Ishlayotgan dasturni to‘xtatish uchun `Ctrl` + `C` tugmalaridan foydalaning. Shu bilan ushbu kirish kursi yakunlanadi! Agar buyruq qatori vositalari haqida ko‘proq bilmoqchi bo‘lsangiz, bepul Git’ga kirish kursimizni o‘tishni qat’iy tavsiya qilamiz!"
Ex().has_chosen(3, [a1, a2, a3])
```
