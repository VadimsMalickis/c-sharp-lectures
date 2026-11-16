# Lekcija: C# Metodes, Parametri un atgriežamas vērtības

## Mācību mērķis

Pēc šīs tēmas apguves students spēs:

- izveidot savas metodes;
- izmantot parametrus;
- izmantot vairākus parametrus;
- veidot metodes ar atgriežamo vērtību (`return`);
- izmantot opcionālos parametrus;
- izmantot `named arguments`;
- izsaukt statiskas metodes savās klasēs;
- izvēlēties piemērotu metodes veidu konkrētai situācijai.

---

# Kas ir metode?

Metode ir nosaukta koda daļa, kas veic noteiktu uzdevumu.

Metodes palīdz:

- atkārtoti izmantot kodu;
- sadalīt programmu mazākās daļās;
- uzlabot koda lasāmību;
- samazināt koda dublēšanos.

---

# Dzīves piemērs

Pieņemsim, ka vairākās vietās jāizvada sveiciens.

Bez metodes:

```csharp
Console.WriteLine("Sveiki!");
Console.WriteLine("Sveiki!");
Console.WriteLine("Sveiki!");
```

Ar metodi:

```csharp
SayHello();
SayHello();
SayHello();
```

---

# Vienkāršākā metode

```csharp
static void SayHello()
{
    Console.WriteLine("Sveiki!");
}
```

Izsaukšana:

```csharp
SayHello();
```

Rezultāts:

```text
Sveiki!
```

---

# Metodes struktūra

```csharp
static void MethodName()
{
    // kods
}
```

Daļas:

```text
static    -> metode pieder klasei
void      -> neko neatgriež
MethodName -> nosaukums
()        -> parametri
{}        -> metodes saturs
```

---

# Metode bez parametriem

```csharp
static void ShowDate()
{
    Console.WriteLine(DateTime.Now);
}
```

Izsaukums:

```csharp
ShowDate();
```

---

# Kas ir parametrs?

Parametrs ir informācija, ko nosūtām metodei.

---

# Viens parametrs

```csharp
static void SayHello(string name)
{
    Console.WriteLine($"Sveiki, {name}!");
}
```

Izsaukums:

```csharp
SayHello("Anna");
```

Rezultāts:

```text
Sveiki, Anna!
```

---

# Vairāki parametri

```csharp
static void ShowStudent(
    string name,
    int age)
{
    Console.WriteLine(
        $"Vārds: {name}");

    Console.WriteLine(
        $"Vecums: {age}");
}
```

Izsaukums:

```csharp
ShowStudent(
    "Jānis",
    18);
```

Rezultāts:

```text
Vārds: Jānis
Vecums: 18
```

---

# Parametru secība

Svarīga ir parametru secība.

Metode:

```csharp
static void PrintInfo(
    string name,
    int age)
{
}
```

Pareizi:

```csharp
PrintInfo("Anna", 18);
```

Nepareizi:

```csharp
PrintInfo(18, "Anna");
```

Kompilācijas kļūda.

---

# Metode ar return

Dažreiz metodei jāatgriež rezultāts.

Tad izmanto:

```csharp
return
```

---

# Aprēķina metode

```csharp
static int Add(
    int a,
    int b)
{
    return a + b;
}
```

Izsaukums:

```csharp
int result =
    Add(5, 3);

Console.WriteLine(result);
```

Rezultāts:

```text
8
```

---

# Kas ir Return Type?

Return Type ir datu tips, kuru metode atgriež.

---

# Piemēri

## Atgriež int

```csharp
static int GetAge()
{
    return 18;
}
```

---

## Atgriež string

```csharp
static string GetName()
{
    return "Anna";
}
```

---

## Atgriež double

```csharp
static double CalculateAverage(
    double a,
    double b)
{
    return (a + b) / 2;
}
```

---

## Atgriež bool

```csharp
static bool IsAdult(
    int age)
{
    return age >= 18;
}
```

---

# Return un void

### Void

```csharp
static void ShowText()
{
    Console.WriteLine("Hello");
}
```

Neko neatgriež.

---

### Return Type

```csharp
static string GetText()
{
    return "Hello";
}
```

Atgriež vērtību.

---

# Opcionālie parametri

Dažreiz parametriem var piešķirt noklusējuma vērtību.

```csharp
static void PrintMessage(
    string text,
    string prefix = "INFO")
{
    Console.WriteLine(
        $"{prefix}: {text}");
}
```

---

# Izsaukšana

Tikai ar obligāto parametru:

```csharp
PrintMessage("Programma palaista");
```

Rezultāts:

```text
INFO: Programma palaista
```

---

Var norādīt arī otro parametru:

```csharp
PrintMessage(
    "Disks nav atrasts",
    "ERROR");
```

Rezultāts:

```text
ERROR: Disks nav atrasts
```

---

# Vairāki opcionālie parametri

```csharp
static void CreateUser(
    string name,
    string role = "User",
    bool active = true)
{
}
```

Izsaukums:

```csharp
CreateUser("Anna");
```

vai

```csharp
CreateUser(
    "Anna",
    "Admin");
```

vai

```csharp
CreateUser(
    "Anna",
    "Admin",
    false);
```

---

# Kas ir Named Arguments?

Parasti argumenti tiek nodoti secībā.

```csharp
CreateUser(
    "Anna",
    "Admin",
    true);
```

Dažreiz tas nav pārskatāmi.

---

# Named Arguments

Var norādīt parametra nosaukumu.

```csharp
CreateUser(
    name: "Anna",
    role: "Admin",
    active: true);
```

Tas padara kodu saprotamāku.

---

# Mainīt secību

Ar `named arguments` parametru secība vairs nav tik svarīga.

```csharp
CreateUser(
    active: true,
    name: "Anna",
    role: "Admin");
```

Programma darbosies pareizi.

---

# Praktisks piemērs

```csharp
SendEmail(
    recipient: "anna@example.com",
    subject: "Pārbaudes darbs",
    priority: true);
```

Šādu kodu ir vieglāk lasīt.

---

# Metožu pārslodze (Overloading)

Vienai metodei var būt vairākas versijas.

```csharp
static int Add(
    int a,
    int b)
{
    return a + b;
}
```

---

```csharp
static double Add(
    double a,
    double b)
{
    return a + b;
}
```

Kompilators izvēlas atbilstošo versiju.

---

# Statiskas metodes savā klasē

Izveidosim savu klasi.

```csharp
class Calculator
{
    public static int Add(
        int a,
        int b)
    {
        return a + b;
    }
}
```

---

# Izsaukšana

```csharp
int result =
    Calculator.Add(10, 20);

Console.WriteLine(result);
```

Rezultāts:

```text
30
```

---

# Vairākas statiskas metodes

```csharp
class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }

    public static int Subtract(
        int a,
        int b)
    {
        return a - b;
    }

    public static int Multiply(
        int a,
        int b)
    {
        return a * b;
    }
}
```

---

# Izsaukšana

```csharp
Console.WriteLine(
    Calculator.Add(5, 3));

Console.WriteLine(
    Calculator.Subtract(10, 4));

Console.WriteLine(
    Calculator.Multiply(2, 6));
```

Rezultāts:

```text
8
6
12
```

---

# Kad izmantot static metodes?

Ja metode:

✅ neveido un neizmanto objektu;

✅ veic aprēķinus;

✅ neglabā individuālus datus.

Piemēri:

```csharp
Math.Sqrt()
Math.Round()
Math.Pow()
```

---

# Reāls piemērs

```csharp
class StudentUtilities
{
    public static bool IsAdult(
        int age)
    {
        return age >= 18;
    }
}
```

Izsaukšana:

```csharp
bool result =
    StudentUtilities.IsAdult(20);

Console.WriteLine(result);
```

Rezultāts:

```text
True
```

---

# Tipiskākās kļūdas

## Aizmirsts return

Nepareizi:

```csharp
static int Add(
    int a,
    int b)
{
}
```

Kļūda.

Pareizi:

```csharp
static int Add(
    int a,
    int b)
{
    return a + b;
}
```

---

## Nepareizs datu tips

Nepareizi:

```csharp
static int GetName()
{
    return "Anna";
}
```

Pareizi:

```csharp
static string GetName()
{
    return "Anna";
}
```

---

## Nepareizs parametru skaits

Metode:

```csharp
Add(5, 3);
```

Nepareizi:

```csharp
Add(5);
```

Kļūda.

---

# Praktiskais uzdevums

Izveido klasi:

```csharp
StudentStatistics
```

Izveido statiskas metodes:

```csharp
GetAverageMark()
```

```csharp
IsPassed()
```

```csharp
ShowStudent()
```

Prasības:

- izmantot parametrus;
- izmantot return;
- izmantot vismaz vienu opcionālo parametru;
- izmantot vismaz vienu named argument.

---

# Kontroljautājumi

1. Kas ir metode?
2. Kāpēc izmanto metodes?
3. Kas ir parametrs?
4. Kas ir return type?
5. Ar ko atšķiras `void` un `int` metode?
6. Kas ir opcionāls parametrs?
7. Kas ir named argument?
8. Kad izmanto static metodes?
9. Kā izsaukt statisku metodi no savas klases?
10. Ko dara `return` atslēgvārds?

---

# Kopsavilkums

✅ Metodes palīdz sadalīt programmu mazākās daļās.

✅ Parametri ļauj nodot informāciju metodei.

✅ Return Type nosaka, kāda tipa vērtību metode atgriezīs.

✅ `void` metodes neko neatgriež.

✅ Opcionālie parametri ļauj definēt noklusējuma vērtības.

✅ Named Arguments uzlabo koda lasāmību.

✅ Static metodes pieder klasei, nevis objektam.

✅ Statiskas metodes izsauc caur klases nosaukumu.

✅ `return` ļauj atgriezt rezultātu izsaucējam.

> Labi izveidotas metodes padara programmu īsāku, lasāmāku un vieglāk uzturamu.