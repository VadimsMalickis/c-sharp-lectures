# C# Lekcija: Value un Reference Variables, Pass-by-Value un Pass-by-Reference

## Mācību mērķi

Pēc šīs lekcijas apguves students spēs:

- Izskaidrot atšķirību starp Value Types un Reference Types.
- Saprast, kā dati tiek glabāti atmiņā.
- Izskaidrot parameteru nodošanu ar pass-by-value un pass-by-reference.
- Prognozēt metožu izsaukumu rezultātus dažādās situācijās.
- Izvairīties no biežākajām kļūdām darbā ar objektiem un parametriem.

---

# Ievads

Metodes ir viens no svarīgākajiem programmēšanas elementiem. Tās ļauj sadalīt programmu mazākās, atkārtoti izmantojamās daļās.

Lai metode varētu veikt darbu ar dažādiem datiem, tai tiek nodoti **parametri**.

Piemēram:

```csharp
class Program
{
    static void Main()
    {
        int number = 10;

        Change(number);

        Console.WriteLine($"number = {number}");
    }

    static void Change(int value)
    {
        value = 50;
    }
}
```

Šeit:

- `max` ir parametrs.
- `5` ir arguments.

Svarīgi saprast ne tikai to, kā parametri tiek nodoti, bet arī **kā dati tiek uzglabāti atmiņā**.

Tieši no tā izriet atšķirība starp:

- Value Types
- Reference Types
- Pass-by-Value
- Pass-by-Reference

---

# Parametri un argumenti

Bieži šos terminus sajauc.

## Parametrs

Mainīgais, kas definēts metodes deklarācijā.

```csharp
void Greet(string name)
{
    Console.WriteLine($"Hello {name}");
}
```

Šeit:

```csharp
string name
```

ir parametrs.

## Arguments

Vērtība, kas tiek nodota metodei.

```csharp
Greet("John");
```

Šeit:

```csharp
"John"
```

ir arguments.

---

# Kas ir Value Type?

Value Type satur pašu vērtību.

Piemēri:

```csharp
int
double
float
bool
char
decimal
struct
enum
DateTime
```

Piemērs:

```csharp
class Program
{
    static void Main()
    {
        int a = 10;
        int b = a;

        b = 20;

        Console.WriteLine($"a = {a}");
        Console.WriteLine($"b = {b}");
    }
}
```

Rezultāts:

```text
10
20
```

## Kāpēc tā notiek?

Kad:

```csharp
int b = a;
```

tiek izveidota pilnīgi jauna kopija.

Atmiņā:

```text
a -> 10
b -> 10
```

Pēc:

```csharp
b = 20;
```

atmiņa izskatās:

```text
a -> 10
b -> 20
```

`a` netiek mainīts.

---

# Kas ir Reference Type?

Reference Type glabā atsauci uz objektu atmiņā.

Piemēri:

```csharp
class
string
array
List<T>
Dictionary<TKey, TValue>
object
dynamic
```

Piemērs:

```csharp
class Program
{
    static void Main()
    {
        int[] numbers1 = { 1, 2, 3 };

        int[] numbers2 = numbers1;

        numbers2[0] = 999;

        Console.WriteLine(numbers1[0]);
    }
}
```

Rezultāts:

```text
999
```

---

# Kāpēc masīvs mainījās?

Abi mainīgie norāda uz vienu un to pašu objektu.

```text
numbers1 ----> [1,2,3] <---- numbers2
```

Pēc:

```csharp
numbers2[0] = 999;
```

Objekts kļūst:

```text
[999,2,3]
```

Tā kā abi norāda uz vienu objektu, izmaiņas redz abi.

---

# Value Types un Reference Types salīdzinājums

| Value Type | Reference Type |
|------------|---------------|
| Glabā pašu vērtību | Glabā atsauci |
| Kopē vērtību | Kopē adresi |
| Izmaiņas neietekmē citus mainīgos | Izmaiņas iestājas visur |
| Parasti Stack | Objekts Heap |
| Piemēri: int, bool | Piemēri: class, array |

---

# Parametru nodošana metodēm

Pēc noklusējuma visi parametri tiek nodoti ar:

## Pass-by-Value

Tas nozīmē:

**tiek kopēta vērtība.**

Piemērs:

```csharp
class Program
{
    static void Main()
    {
        int number = 10;

        Change(number);

        Console.WriteLine($"number = {number}");
    }

    static void Change(int value)
    {
        value = 50;
    }
}
```

Rezultāts:

```text
10
```

---

# Kas notika?

Metode saņēma kopiju:

```text
number -> 10

value -> 10
```

Mainījās tikai:

```text
value -> 50
```

Oriģinālais mainīgais palika nemainīgs.

---

# Pass-by-Value Reference Type gadījumā

Šis ir viens no biežāk sastopamiem jautājumiem.

Piemērs:

```csharp
class Program
{
    static void Main()
    {
        int[] data = { 1, 2, 3 };

        Change(data);

        Console.WriteLine(data[0]);
    }

    void Change(int[] arr)
    {
        arr[0] = 999;
    }
}


```

Rezultāts:

```text
999
```

---

# Vai tas nav Pass-by-Reference?

Nē.

Tiek nodota **atsauces kopija**.

```text
data ----> [1,2,3] <---- arr
```

Gan `data`, gan `arr` norāda uz vienu objektu.

Mainot objekta saturu:

```csharp
arr[0] = 999;
```

izmaiņas redzamas arī ārpus metodes.

---

# Mēģinām pāradresēt atsauci

```csharp
class Program
{
    static void Main()
    {
        int[] data = { 1, 2, 3 };
        Replace(data);
        Console.WriteLine(data[0]);
    }

    void Replace(int[] arr)
    {
        arr = new int[] { 9, 9, 9 }; // arr mainīgā tiek ierakstīta jauna atsauce
    }
}
```

Rezultāts:

```text
1
```

Kāpēc?

Jo metode mainīja tikai lokālās atsauces kopiju.

---

# Pass-by-Reference ar ref

Ja nepieciešams mainīt arī sākotnejo mainīgo, izmantojam `ref`.

```csharp
class Program
{
    static void Main()
    {
        int number = 10;
        Change(ref number);
        Console.WriteLine(number);
    }

    void Change(ref int value)
    {
        value = 50;
    }
}



```

Rezultāts:

```text
50
```

---

# Metožu Scope (Darbības apgabals)

Mainīgie ir pieejami tikai noteiktā programmas daļā.

```csharp
void Test()
{
    int x = 10;
}

Console.WriteLine(x);
```

Kompilācijas kļūda:

```text
The name 'x' does not exist in the current context
```

---



# Biežākās kļūdas

## 1. Pieņēmums, ka objekti tiek kopēti

```csharp
List<int> a = new();
List<int> b = a;
```

Šeit kopējas atsauce, nevis objekts.

---


## 3. Sajauc Value Type un Reference Type

```csharp
int a = 10;
int b = a;
```

Nav tas pats kas:

```csharp
List<int> a = new();
List<int> b = a;
```

---

# Pašpārbaudes uzdevumi

Pirms palaiž programmu, mēģini noteikt rezultātu. Pēc tam pārbaudi savu atbildi, izpildot kodu.

## Jautājums Nr.1 - Value Type

**Kāds būs programmas izvade?**

```csharp
class Program
{
    static void Main()
    {
        int a = 10;
        int b = a;

        b = 20;

        Console.WriteLine($"a = {a}");
        Console.WriteLine($"b = {b}");
    }
}
```

### Atbilžu varianti

- A)

```text
a = 10
b = 20
```

- B)

```text
a = 20
b = 20
```

- C)

```text
a = 10
b = 10
```

<details>
<summary>Parādīt pareizo atbildi</summary>

**Pareizā atbilde:** A

`int` ir Value Type. Mainīgajā `b` tiek izveidota neatkarīga vērtības kopija.

</details>

---

## Jautājums Nr.2 - Reference Type

**Kāds būs programmas izvads?**

```csharp
class Program
{
    static void Main()
    {
        int[] numbers1 = { 1, 2, 3 };

        int[] numbers2 = numbers1;

        numbers2[0] = 999;

        Console.WriteLine(numbers1[0]);
    }
}
```

### Atbilžu varianti

- A)

```text
1
```

- B)

```text
999
```

- C)

```text
Kompilācijas kļūda
```

<details>
<summary>Parādīt pareizo atbildi</summary>

**Pareizā atbilde:** B

Masīvi ir Reference Types. Abi mainīgie norāda uz vienu un to pašu masīvu.

</details>

---

## Jautājums Nr.3 - Pass-by-Value

**Kāds būs programmas izvads?**

```csharp
class Program
{
    static void Main()
    {
        int x = 5;

        Increase(x);

        Console.WriteLine(x);
    }

    static void Increase(int number)
    {
        number += 10;
    }
}
```

### Atbilžu varianti

- A)

```text
5
```

- B)

```text
10
```

- C)

```text
15
```

<details>
<summary>Parādīt pareizo atbildi</summary>

**Pareizā atbilde:** A

Parametrs `number` saņem `x` kopiju. Izmaiņas notiek tikai metodes iekšienē.

</details>

---

## Jautājums Nr.4 - Pass-by-Value ar Reference Type

**Kāds būs programmas izvads?**

```csharp
class Program
{
    static void Main()
    {
        string[] names =
        {
            "Anna",
            "Jānis"
        };

        ChangeName(names);

        Console.WriteLine(names[0]);
    }

    static void ChangeName(string[] students)
    {
        students[0] = "Marta";
    }
}
```

### Atbilžu varianti

- A)

```text
Anna
```

- B)

```text
Marta
```

- C)

```text
Jānis
```

<details>
<summary>Parādīt pareizo atbildi</summary>

**Pareizā atbilde:** B

Metode saņem atsauces kopiju, bet abi mainīgie joprojām norāda uz vienu objektu.

</details>


## Papildjautājums Nr.7 - Klases objekts (Reference Type)

**Kāds būs programmas izvads?**

```csharp
using System;

class Student
{
    public string Name { get; set; }
}

class Program
{
    static void Main()
    {
        Student student1 = new Student();
        student1.Name = "Anna";

        Student student2 = student1;

        student2.Name = "Marta";

        Console.WriteLine(student1.Name);
    }
}
```

### Atbilžu varianti

- A)

```text
Anna
```

- B)

```text
Marta
```

- C)

```text
Kompilācijas kļūda
```

<details>
<summary>Parādīt pareizo atbildi</summary>

**Pareizā atbilde:** B

Klases (`class`) ir **Reference Types**.

Kad tiek izpildīts:

```csharp
Student student2 = student1;
```

netiek izveidota jauna objekta kopija. Abi mainīgie (`student1` un `student2`) norāda uz vienu un to pašu objektu atmiņā.

Atmiņas shēma:

```text
student1 ---->
             
                    Student
                    Name = "Anna"

student2 ---->
```

Pēc izpildes:

```csharp
student2.Name = "Marta";
```

objekta stāvoklis kļūst:

```text
Student
Name = "Marta"
```

Tā kā abi mainīgie norāda uz šo pašu objektu, rezultāts būs:

```text
Marta
```

</details>

---

---


# Kopsavilkums

Šajā lekcijā apguvām:

✅ Parametrus un argumentus

✅ Value Types

✅ Reference Types

✅ Pass-by-Value

✅ Pass-by-Reference

Galvenais princips:

> Value Type glabā pašu vērtību, bet Reference Type glabā atsauci uz objektu. Pēc noklusējuma C# parametrus nodod ar Pass-by-Value, taču ar `ref`, `out` un `in` iespējams izmantot Pass-by-Reference mehānismus.

---

# Papildu mācību materiāli

## Microsoft Learn

### Method Parameters

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters

### Methods

https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods

### Reference Types

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types

### Value Types

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types

### ref keyword

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/ref

### out keyword

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out

### in keyword

https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in-parameter-modifier

---

## Video Materiāli

### C# Reference vs Value Types (IAmTimCorey)

https://www.youtube.com/watch?v=fd5x1YxXhWQ

### Pass By Value vs Pass By Reference (Nick Chapsas)

https://www.youtube.com/watch?v=1sD5WmC8Y5A

### C# Ref, Out and In Parameters

https://www.youtube.com/results?search_query=c%23+ref+out+in+parameters

---

## Interaktīvi resursi

### SharpLab

https://sharplab.io/

Ļauj analizēt C# kodu un redzēt, kā tas tiek pārveidots IL kodā.

### .NET Fiddle

https://dotnetfiddle.net/

Tiešsaistes vide C# eksperimentiem.

### Microsoft Learn C# Path

https://learn.microsoft.com/en-us/training/paths/get-started-c-sharp-part-1/

---

# Pašpārbaudes jautājumi

1. Kāda ir galvenā atšķirība starp Value Type un Reference Type?
2. Kas ir parametrs un kas ir arguments?
3. Ko nozīmē Pass-by-Value?
4. Kāpēc masīva elementa maiņa metodē ietekmē sākotnējo masīvu?
5. Kas notiek, ja lokālu mainīgo mēģina izmantot ārpus metodes?
6. Kāda būs izdruka:

```csharp
class Program
{
    static void Main()
    {
        int x = 5;
        Test(ref x);
        Console.WriteLine(x);
    }

    void Test(ref int n)
    {
        n += 10;
    }
}
```