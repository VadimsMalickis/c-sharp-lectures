# Lekcija: C# Konstruktori, Getter un Setter

## Mācību mērķis

Pēc šīs tēmas apguves students spēs:

- paskaidrot, kas ir konstruktors;
- izveidot konstruktorus ar un bez parametriem;
- saprast konstruktoru pielietojumu;
- izveidot īpašības (*Properties*) ar `get` un `set`;
- paskaidrot datu enkapsulācijas (Encapsulation) nozīmi;
- izmantot getterus un setterus datu validācijai.

---

# Kas ir konstruktors?

Konstruktors ir īpaša metode, kas tiek izsaukta automātiski objekta izveides brīdī.

Piemērs:

```csharp
Student s = new Student();
```

Kad izpildās:

```csharp
new Student();
```

automātiski tiek izsaukts konstruktors.

---

# Kāpēc nepieciešami konstruktori?

Pieņemsim, ka katram studentam jāpiešķir sākotnējās vērtības.

Bez konstruktora:

```csharp
Student s = new Student();

s.Name = "Anna";
s.Age = 18;
```

Ar konstruktoru:

```csharp
Student s =
    new Student("Anna", 18);
```

Kods kļūst īsāks un drošāks.

---

# Vienkāršākais konstruktors

```csharp
class Student
{
    public Student()
    {
        Console.WriteLine("Objekts izveidots!");
    }
}
```

Izmantošana:

```csharp
Student s = new Student();
```

Rezultāts:

```text
Objekts izveidots!
```

---

# Konstruktora pazīmes

Konstruktors:

✅ Sakrīt ar klases nosaukumu

✅ Tam nav atgriežamā tipa

✅ Tiek izsaukts automātiski

---

# Nepareizs piemērs

```csharp
public void Student()
{
}
```

Šī nav konstruktora definīcija.

Tā ir parasta metode.

---

# Pareizs piemērs

```csharp
public Student()
{
}
```

---

# Konstruktors bez parametriem

To sauc par noklusējuma konstruktoru.

```csharp
class Student
{
    public string Name;

    public Student()
    {
        Name = "Nezināms";
    }
}
```

Izmantošana:

```csharp
Student s = new Student();

Console.WriteLine(s.Name);
```

Rezultāts:

```text
Nezināms
```

---

# Konstruktors ar parametriem

Ļauj nodot datus objekta izveides laikā.

```csharp
class Student
{
    public string Name;

    public Student(string name)
    {
        Name = name;
    }
}
```

Izmantošana:

```csharp
Student s = new Student("Jānis");

Console.WriteLine(s.Name);
```

Rezultāts:

```text
Jānis
```

---

# Vairāki parametri

```csharp
class Student
{
    public string Name;
    public int Age;

    public Student(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

Izmantošana:

```csharp
Student s =
    new Student("Anna", 17);
```

---

# Konstruktora galvenā ideja

Objekts tiek uzreiz izveidots korektā stāvoklī.

```csharp
Student s =
    new Student("Anna", 17);
```

nav jāatceras vēlāk piešķirt visas vērtības.

---

# Vairāki konstruktori (Overloading)

Vienai klasei var būt vairāki konstruktori.

```csharp
class Book
{
    public string Title;

    public Book()
    {
        Title = "Nezināma grāmata";
    }

    public Book(string title)
    {
        Title = title;
    }
}
```

Izmantošana:

```csharp
Book b1 = new Book();

Book b2 =
    new Book("C# Pamati");
```

---

# Konstruktori reālajā dzīvē

Bibliotēkas sistēma:

```csharp
Book book =
    new Book(
        "C# Pamati",
        "Jānis Ozols",
        2025);
```

Students:

```csharp
Student student =
    new Student(
        "Anna",
        18,
        "IT-21");
```

Bankas konts:

```csharp
BankAccount account =
    new BankAccount(
        "LV01BANK123");
```

---

# C# `ToString()` Metode

## Mācību mērķis

Pēc šīs tēmas apguves students spēs:

- paskaidrot, kas ir `ToString()` metode;
- izmantot `ToString()` dažādiem datu tipiem;
- formatēt skaitļus un datumus;
- pārrakstīt (`override`) `ToString()` savās klasēs;
- saprast, kāpēc `ToString()` ir svarīga objektorientētajā programmēšanā.

---

# Kas ir `ToString()`?

`ToString()` ir metode, kas pārveido objektu par tekstu (`string`).

Vienkāršāk sakot:

> `ToString()` ļauj iegūt objekta tekstuālu attēlojumu.

Piemērs:

```csharp
int number = 25;

string text = number.ToString();

Console.WriteLine(text);
```

Rezultāts:

```text
25
```

Šeit skaitlis `25` tika pārveidots par tekstu `"25"`.

---

# Kāpēc nepieciešama ToString()?

Datori glabā datus dažādos tipos:

```csharp
int
double
bool
DateTime
Student
Book
```

Bet cilvēkiem informācija parasti jāredz tekstā.

Piemēram:

```csharp
Console.WriteLine(price);
```

Aizkulisēs bieži tiek izmantota tieši:

```csharp
price.ToString()
```

---

# ToString() ar veseliem skaitļiem

```csharp
int age = 18;

string result = age.ToString();

Console.WriteLine(result);
```

Rezultāts:

```text
18
```

---

# ToString() ar double

```csharp
double price = 19.99;

string text = price.ToString();

Console.WriteLine(text);
```

Rezultāts (atkarībā no kultūras):

```text
19,99
```

vai

```text
19.99
```

---

# ToString() ar bool

```csharp
bool active = true;

Console.WriteLine(
    active.ToString());
```

Rezultāts:

```text
True
```

---

# ToString() ar DateTime

```csharp
DateTime today = DateTime.Now;

Console.WriteLine(
    today.ToString());
```

Piemērs:

```text
19.11.2026 10:35:21
```

---

# ToString() izmantošana virkņu veidošanai

Bez `ToString()`:

```csharp
int age = 18;

Console.WriteLine(
    "Vecums: " + age);
```

Ar `ToString()`:

```csharp
int age = 18;

Console.WriteLine(
    "Vecums: " + age.ToString());
```

Rezultāts:

```text
Vecums: 18
```

---

# Kāpēc ToString() ir pieejama visiem objektiem?

Visas C# klases manto no pamatklases:

```csharp
Object
```

Pilnais nosaukums:

```csharp
System.Object
```

Šajā klasē jau ir definēta:

```csharp
ToString()
```

Tāpēc to var izmantot gandrīz jebkuram objektam.

---

# Piemērs ar klasi

```csharp
class Student
{
    public string Name;
}
```

```csharp
Student student =
    new Student();

Console.WriteLine(
    student.ToString());
```

Rezultāts:

```text
Student
```

vai

```text
ConsoleApp.Student
```

---

# Kāpēc tas notiek?

Noklusējuma `ToString()` atgriež klases nosaukumu.

Tāpēc bieži programmētāji šo metodi pārraksta.

---

# Override ToString()

Izveidosim savu versiju.

```csharp
class Student
{
    public string Name;
    public int Age;

    public override string ToString()
    {
        return $"{Name}, {Age}";
    }
}
```

---

# Izmantošana

```csharp
Student student =
    new Student();

student.Name = "Anna";
student.Age = 18;

Console.WriteLine(student);
```

Rezultāts:

```text
Anna, 18
```

---

# Priekšrocība

Bez override:

```text
ConsoleApp.Student
```

Ar override:

```text
Anna, 18
```

Daudz informatīvāk.

---

# ToString() un Console.WriteLine()

Šie divi kodi ir līdzvērtīgi.

```csharp
Console.WriteLine(student);
```

un

```csharp
Console.WriteLine(
    student.ToString());
```

`Console.WriteLine()` automātiski izsauc `ToString()`.

---

# Skaitļu formatēšana

`ToString()` ļauj norādīt formātu.

---

## Divas zīmes aiz komata

```csharp
double price = 12.3456;

Console.WriteLine(
    price.ToString("F2"));
```

Rezultāts:

```text
12.35
```

---

## Bez cipariem aiz komata

```csharp
double price = 12.987;

Console.WriteLine(
    price.ToString("F0"));
```

Rezultāts:

```text
13
```

---

# Valūtas formāts

```csharp
double price = 25.5;

Console.WriteLine(
    price.ToString("C"));
```

Rezultāts:

```text
25,50 €
```

---

# Procenti

```csharp
double success = 0.85;

Console.WriteLine(
    success.ToString("P"));
```

Rezultāts:

```text
85,00 %
```

---

# Datuma formatēšana

---

## Tikai datums

```csharp
DateTime today =
    DateTime.Now;

Console.WriteLine(
    today.ToString("d"));
```

Rezultāts:

```text
19.11.2026
```

---

## Gads-Mēnesis-Diena

```csharp
Console.WriteLine(
    today.ToString("yyyy-MM-dd"));
```

Rezultāts:

```text
2026-11-19
```

---

## Laiks

```csharp
Console.WriteLine(
    today.ToString("HH:mm"));
```

Rezultāts:

```text
10:35
```

---

# Reāls piemērs

Studentu sistēma:

```csharp
class Student
{
    public string Name;
    public double AverageMark;

    public override string ToString()
    {
        return
            $"Students: {Name}, " +
            $"Vidējā atzīme: {AverageMark:F2}";
    }
}
```

Izmantošana:

```csharp
Student student =
    new Student
    {
        Name = "Jānis",
        AverageMark = 7.6667
    };

Console.WriteLine(student);
```

Rezultāts:

```text
Students: Jānis, Vidējā atzīme: 7.67
```

---

# ToString() kolekcijās

```csharp
List<Student> students =
    new List<Student>();
```

Ja ir pārrakstīts `ToString()`:

```csharp
foreach (Student s in students)
{
    Console.WriteLine(s);
}
```

informācija būs daudz lasāmāka.

---

# Tipiskākās kļūdas

## Aizmirsts override

Nepareizi:

```csharp
public string ToString()
{
}
```

Pareizi:

```csharp
public override string ToString()
{
}
```

---

## Aizmirsts return

Nepareizi:

```csharp
public override string ToString()
{
}
```

Kompilācijas kļūda.

---

## Nepareizs atgriežamais tips

Nepareizi:

```csharp
public override int ToString()
{
}
```

Pareizi:

```csharp
public override string ToString()
{
}
```

---


# Kontroljautājumi

1. Kas ir `ToString()` metode?
2. Kādu datu tipu tā atgriež?
3. Kurā klasē sākotnēji definēta `ToString()`?
4. Kāpēc izmanto `override ToString()`?
5. Ko atgriež noklusējuma `ToString()`?
6. Kā noformatēt skaitli ar divām zīmēm aiz komata?
7. Kā izvadīt datumu formātā `yyyy-MM-dd`?
8. Vai `Console.WriteLine(object)` izmanto `ToString()`?
9. Kāpēc `ToString()` ir noderīga atkļūdošanā?
10. Kādu ieguvumu dod pārrakstīta `ToString()` metode savās klasēs?

---

# Kopsavilkums

✅ `ToString()` pārvērš objektu tekstā.

✅ Tā pieejama visiem objektiem, jo nāk no `System.Object`.

✅ Skaitļiem, datumiem un citiem tipiem `ToString()` ļauj formatēt izvadi.

✅ `override ToString()` ļauj definēt, kā objekts jāattēlo tekstā.

✅ `Console.WriteLine()` automātiski izmanto `ToString()`.

✅ Pārrakstīta `ToString()` metode padara objektus saprotamākus un atvieglo atkļūdošanu.

> `ToString()` ir viena no visbiežāk izmantotajām metodēm C# valodā, jo tā savieno programmas datus ar cilvēkam saprotamu tekstu.

---

# Kas ir Properties?

Līdz šim izmantojām publiskus laukus.

```csharp
public int Age;
```

Tas nav ideāls risinājums.

Jebkurš var ierakstīt:

```csharp
student.Age = -50;
```

Kas nav korekti.

---

# Getter un Setter

Properties ļauj kontrolēt datu piekļuvi.

```csharp
public int Age
{
    get;
    set;
}
```

---

# Kas ir get?

Getter atgriež vērtību.

```csharp
Console.WriteLine(
    student.Age);
```

Tiek izmantots:

```csharp
get
```

---

# Kas ir set?

Setter piešķir vērtību.

```csharp
student.Age = 18;
```

Tiek izmantots:

```csharp
set
```

---

# Auto-implemented Property

Visizplatītākais variants.

```csharp
public string Name
{
    get;
    set;
}
```

Saīsināta forma.

Kompilators pats izveido slēpto lauku.

---

# Pilns variants

```csharp
private string name;

public string Name
{
    get
    {
        return name;
    }

    set
    {
        name = value;
    }
}
```

Tas dara tieši to pašu.

---

# Kāpēc izmantot Properties?

Lai validētu datus.

---

# Piemērs

```csharp
private int age;

public int Age
{
    get
    {
        return age;
    }

    set
    {
        if (value >= 0)
        {
            age = value;
        }
    }
}
```

---

# Kas ir value?

Setterī rezervētais mainīgais:

```csharp
student.Age = 18;
```

Šeit:

```csharp
value = 18
```

---

# Validācijas piemērs

```csharp
Student student =
    new Student();

student.Age = -5;
```

Vecums netiks saglabāts.

Jo:

```csharp
if (value >= 0)
```

nosacījums nav izpildīts.

---

# Tikai lasāma īpašība

```csharp
public string University
{
    get;
}
```

Vērtību var lasīt:

```csharp
Console.WriteLine(student.University);
```

Bet nevar mainīt:

```csharp
student.University = "RTU";
```

Kļūda.

---

# Tikai rakstāma īpašība

Retāk sastopama.

```csharp
private string password;

public string Password
{
    set
    {
        password = value;
    }
}
```

---

# Privāts Setter

Ļoti populārs risinājums.

```csharp
public string StudentId
{
    get;
    private set;
}
```

Lasīt drīkst visi.

Mainīt drīkst tikai pati klase.

---

# Properties un konstruktors kopā

```csharp
class Student
{
    public string Name
    {
        get;
        set;
    }

    public int Age
    {
        get;
        set;
    }

    public Student(
        string name,
        int age)
    {
        Name = name;
        Age = age;
    }
}
```

Izmantošana:

```csharp
Student student =
    new Student(
        "Anna",
        18);
```

---

# Reāls piemērs

```csharp
class Book
{
    public string Title
    {
        get;
        set;
    }

    public int Year
    {
        get;
        set;
    }

    public Book(
        string title,
        int year)
    {
        Title = title;
        Year = year;
    }
}
```

Objekta veidošana:

```csharp
Book book =
    new Book(
        "C# Pamati",
        2025);
```

---

# Enkapsulācija

Getter un setter ir daļa no OOP principa:

```text
Encapsulation
```

jeb datu paslēpšana.

Ideja:

```text
Neļauj lietotājiem piekļūt datiem tieši.
```

Tā vietā:

```text
Kontrolē piekļuvi caur Properties.
```

---

# Tipiskākās kļūdas

## Public lauki visur

```csharp
public int Age;
```

Labāk:

```csharp
public int Age
{
    get;
    set;
}
```

---

## Konstruktors ar nepareizu nosaukumu

Nepareizi:

```csharp
public void Student()
{
}
```

Pareizi:

```csharp
public Student()
{
}
```

---

## Getter bez return

Nepareizi:

```csharp
get
{
}
```

Pareizi:

```csharp
get
{
    return age;
}
```

---

# Praktiskais uzdevums

Izveido klasi:

```csharp
Car
```

Īpašības:

```csharp
Brand
Year
Mileage
```

Prasības:

- izmantot Properties;
- izveidot konstruktoru;
- nepieļaut negatīvu nobraukumu;
- izvadīt informāciju par automašīnu.

Piemērs:

```csharp
Car car =
    new Car(
        "Audi",
        2022,
        15000);
```

---

# Kontroljautājumi

1. Kas ir konstruktors?
2. Kad tiek izsaukts konstruktors?
3. Vai konstruktoram ir atgriežamais tips?
4. Kāpēc izmanto konstruktorus?
5. Kas ir getter?
6. Kas ir setter?
7. Kas ir `value` setterī?
8. Kāpēc izmantot Properties lauku vietā?
9. Kas ir enkapsulācija?
10. Kā ierobežot datu mainīšanu no ārpuses?

---

# Kopsavilkums

✅ Konstruktors ir īpaša metode objekta inicializēšanai.

✅ Konstruktors tiek izsaukts automātiski, izmantojot `new`.

✅ Vienai klasei var būt vairāki konstruktori.

✅ Getter (`get`) lasa vērtību.

✅ Setter (`set`) piešķir vērtību.

✅ Properties ļauj kontrolēt piekļuvi datiem.

✅ Properties palīdz validēt lietotāja ievadītos datus.

✅ Getter un setter ir svarīga enkapsulācijas daļa.

✅ Reālos projektos Properties tiek izmantotas daudz biežāk nekā publiski lauki.

> Labs OOP kods neļauj nekontrolēti mainīt objektu datus. Konstruktori nodrošina korektu objekta izveidi, bet Properties kontrolē piekļuvi šiem datiem visā programmas darbības laikā.