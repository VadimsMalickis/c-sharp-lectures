# Pašpārbaudes uzdevumi
## Value Types, Reference Types, Pass-by-Value un Pass-by-Reference

**Uzdevums:** Neizpildot programmu, nosaki, kāds būs tās izvads. Pēc tam pārbaudi savu atbildi, palaižot kodu.

---

## Jautājums Nr.1 - Value Type kopēšana

```csharp
class Program
{
    static void Main()
    {
        int a = 15;
        int b = a;

        b = 30;

        Console.WriteLine(a);
    }
}
```

**Kāds būs programmas izvade?**

---

## Jautājums Nr.2 - Divi Value Type mainīgie

```csharp
class Program
{
    static void Main()
    {
        int x = 5;
        int y = x;

        x = 10;

        Console.WriteLine(y);
    }
}
```

**Kāds būs programmas izvade?**

---

## Jautājums Nr.3 - Reference Type masīvs

```csharp
class Program
{
    static void Main()
    {
        int[] numbers1 = { 1, 2, 3 };
        int[] numbers2 = numbers1;

        numbers1[1] = 99;

        Console.WriteLine(numbers2[1]);
    }
}
```

**Kāds būs programmas izvade?**

---

## Jautājums Nr.4 - Pass-by-Value

```csharp
using System;

class Program
{
    static void Main()
    {
        int number = 20;

        Change(number);

        Console.WriteLine(number);
    }

    static void Change(int value)
    {
        value = 50;
    }
}
```

**Kāds būs programmas izvade?**

---

## Jautājums Nr.5 - Pass-by-Value ar aprēķinu

```csharp
class Program
{
    static void Main()
    {
        int score = 60;

        AddPoints(score);

        Console.WriteLine(score);
    }

    static void AddPoints(int points)
    {
        points += 15;
    }
}
```

**Kāds būs programmas izvads?**

---

## Jautājums Nr.6 - Reference Type parametrs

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

        UpdateName(names);

        Console.WriteLine(names[0]);
    }

    static void UpdateName(string[] students)
    {
        students[0] = "Marta";
    }
}
```

**Kāds būs programmas izvads?**

---

## Jautājums Nr.7 - Atsauces pāradresēšana

```csharp
class Program
{
    static void Main()
    {
        int[] data = { 1, 2, 3 };

        ReplaceArray(data);

        Console.WriteLine(data[0]);
    }

    static void ReplaceArray(int[] arr)
    {
        arr = new int[] { 10, 20, 30 };
    }
}
```

**Kāds būs programmas izvads?**

---

## Jautājums Nr.8 - Pass-by-Reference ar ref

```csharp
using System;

class Program
{
    static void Main()
    {
        int value = 8;

        DoubleValue(ref value);

        Console.WriteLine(value);
    }

    static void DoubleValue(ref int number)
    {
        number *= 2;
    }
}
```

**Kāds būs programmas izvade?**

---

## Jautājums Nr.9 - Klases objekts Reference Type

```csharp
class Student
{
    public string N*me { get; set; }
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

**Kāds būs programmas izvads?**

---

## Jautājums Nr.10 - Objekts kā parametrs

```csharp
class Student
{
    public string N*me { get; set; }
}

class Program
{
    static void Main()
   {
        Student student = new Student();
        student.Name = "Anna";

        ChangeStudent(student);

        Console.WriteLine(student.Name);
    }

    static void ChangeStudent(Student s)
    {
        s.Name = "Jānis";
    }
}
```

**Kāds būs pragrammas izvade?**

---

#*Papildjautājums Nr.1 - ref ar objektu

```csharp
class Student
{
   public string Name { get; set; }
}

class Program
{
    static void Main()
    {
        Student student = new Student();
        student.Name = "Anna";

        ReplaceStudent(ref student);

        Console.WriteLine(student.Name);
    }

    static void ReplaceStudent(ref Student s)
    {
        s = new Student();
        s.Name = "Marta";
    }
}
```

**Kāds būs programmas izvads?**

---
# Papildjautājums Nr.12 - Sarežģītāks piemērs

```csharp
class Program {
    static void Main()
    {
        int[] numbers = { 5,*10, 15 };

        Modify(numbers);

        Console.WriteLine(numbers[2]);
    }

    static void Modify(int[] values)
    {
        values[2] = values[0] + values[1];
    }
```

**Kāds būs programmas izvade?**