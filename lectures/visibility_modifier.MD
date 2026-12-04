# C# Lekcija: Redzamības Modifikatori, Klases Lauki un Metodes

## Mācību mērķi

Pēc šīs lekcijas apguves students spēs:

- Izskaidrot, kas ir piekļuves jeb redzamības modifikatori.
- Izmantot `public` un `private`.
- Veidot klases laukus (fields).
- Veidot klases metodes.
- Saprast datu enkapsulācijas pamatprincipus.
- Kontrolēt piekļuvi klases datiem.
- Izmantot redzamības modifikatorus klasēm.

---

# Ievads

Līdz šim esam izveidojuši klases un objektus:

```csharp
Student student = new Student();
```

Tomēr rodas svarīgs jautājums:

**Vai visiem programmas objektiem drīkst piekļūt visiem datiem?**

Parasti nē.

Programmatūras izstrādē bieži nepieciešams pasargāt datus no nejaušas vai nepareizas modificēšanas.

Šim nolūkam C# izmanto **redzamības modifikatorus** (Access Modifiers).

---

# Kas ir redzamības modifikators?

Redzamības modifikators nosaka:

- Kurš var piekļūt klasei?
- Kurš var piekļūt laukiem?
- Kurš var izsaukt metodes?

Divi pamatmodifikatori ir:

- `public`
- `private`

---

# Klases lauki (Fields)

Lauks ir mainīgais, kas pieder klasei.

Piemērs:

```csharp
class Student
{
    public string Name;
    public int Grade;
}
```

Šeit klasei ir divi lauki:

- `Name`
- `Grade`

---

# Piekļuve laukiem

```csharp
using System;

class Student
{
    public string Name;
    public int Grade;
}

class Program
{
    static void Main()
    {
        Student student = new Student();

        student.Name = "Anna";
        student.Grade = 9;

        Console.WriteLine(student.Name);
        Console.WriteLine(student.Grade);
    }
}
```

Rezultāts:

```text
Anna
9
```

Tā kā abi lauki ir `public`, tie ir pieejami no jebkuras vietas programmā.

---

# Public lauks

Atslēgvārds:

```csharp
public
```

nozīmē:

> Šim elementam var piekļūt no jebkuras vietas programmā.

Piemērs:

```csharp
public string Name;
```

---

# Private lauks

Atslēgvārds:

```csharp
private
```

nozīmē:

> Šim elementam var piekļūt tikai pašas klases ietvaros.

Piemērs:

```csharp
class Student
{
    private string Name;
}
```

---

# Private lauka piemērs

```csharp
using System;

class Student
{
    private string Name;
}

class Program
{
    static void Main()
    {
        Student student = new Student();

        student.Name = "Anna";
    }
}
```

Rezultāts:

```text
Kompilācijas kļūda
```

Kļūdas iemesls:

```text
'Student.Name' is inaccessible due to its protection level
```

Jo lauks ir pieejams tikai klasē `Student`.

---

# Kāpēc izmantot private?

Aplūkosim piemēru:

```csharp
class Student
{
    public int Grade;
}
```

Tad iespējams izdarīt:

```csharp
student.Grade = -500;
```

vai

```csharp
student.Grade = 1000;
```

kas nav loģiski.

Lai aizsargātu datus, klases laukus parasti veido kā `private`.

---

# Privāts lauks un publiska metode

```csharp
using System;

class Student
{
    private int grade;

    public void SetGrade(int newGrade)
    {
        if (newGrade >= 0 && newGrade <= 10)
        {
            grade = newGrade;
        }
    }

    public void ShowGrade()
    {
        Console.WriteLine(grade);
    }
}

class Program
{
    static void Main()
    {
        Student student = new Student();

        student.SetGrade(8);

        student.ShowGrade();
    }
}
```

Rezultāts:

```text
8
```

---

# Klases metodes

Metode ir darbība, ko objekts spēj veikt.

Piemērs:

```csharp
class Student
{
    public void Introduce()
    {
        Console.WriteLine("Sveiki!");
    }
}
```

Izsaukšana:

```csharp
student.Introduce();
```

---

# Public metode

```csharp
public void Introduce()
{
    Console.WriteLine("Sveiki!");
}
```

Šo metodi var izsaukt no jebkuras vietas programmā.

---

width
height
```
 
Metode:
 
```csharp
CalculateArea()
```
 
aprēķina laukumu.
 
---
 
# Kopsavilkums
 
Šajā lekcijā apguvām:
 
✅ Klases laukus (Fields)
 
✅ Klases metodes (Methods)
 
✅ `public`
 
✅ `private`
 
✅ Enkapsulācijas pamatprincipus
 
✅ Privāto datu aizsardzību
 
✅ Publiskās un privātās metodes
 
✅ Redzamības modifikatorus klasēm
 
Galvenais princips:
 
> Klases laukus parasti veido kā `private`, bet piekļuvi tiem nodrošina ar `public` metodēm vai īpašībām (Properties). Tas palīdz veidot drošāku, uzturamāku un profesionālāku kodu.
 
---
 
# Papildu materiāli

### Access Modifiers
 
https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers
 
### Fields
 
https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/fields
 
### Methods
 
https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods
 
### Encapsulation
 
https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/oop

---
 
# Pašpārbaudes jautājumi
1. Kāda ir atšķirība starp `public` un `private`?
2. Kas ir klases lauks (field)?
3. Kāpēc laukus bieži veido kā `private`?
4. Vai `private` metodi var izsaukt no citas klases?
5. Kas ir enkapsulācija?
6. Kāda ir atšķirība starp publisku un privātu metodi?
7. Ko nozīmē `internal class`?
8. Vai top-level klase var būt `private`?
9. Kā piekļūt privātam laukam no citas klases?
10. Kāpēc datu validācija ir svarīga?