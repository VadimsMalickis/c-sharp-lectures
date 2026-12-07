# Pašpārbaudes uzdevumi
## Value Types, Reference Types, Pass-by-Value un Pass-by-Reference

**Uzdevums:** Neizpildot programmu, nosaki, kāds būs tās izvads. Pēc tam pārbaudi savu atbildi, palaižot kodu.

---

## Jautājums Nr.1 - Value Type kopēšana

```csharp
using System;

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

**Kāds būs programmas izvads?**

---

## Jautājums Nr.2 - Divi Value Type mainīgie

```csharp
using System;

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

**Kāds būs programmas izvads?**

---

## Jautājums Nr.3 - Reference Type masīvs

```csharp
using System;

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

**Kāds būs programmas izvads?**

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

**Kāds būs programmas izvads?**

---

## Jautājums Nr.5 - Pass-by-Value ar aprēķinu

```csharp
using System;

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
using System;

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
using System;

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

**Kāds būs progr*mmas izvads?**

---

## Jautājums*Nr.9 - Klases objekts *Reference Type)

```csharp
using S*stem;

*lass Student
{
    public string N*me { get; set; }
}

class Program
*
   *static void Main()
    {
        S*udent student1 = new Student();
  *     student1.Name = "Anna";

    *   Student student2 = student1*

        student2.Name = "Marta";*
*       Console.WriteLine(student1.*ame);
    }
}
```

**Kāds būs prog*ammas izvads?**

---

## Jautājums*Nr.10 - Objekts kā*parametrs

```csharp
using System;*
*lass Student
{
    public string N*me { get; set; }
}

class Program
*
    static void Main()
*   {
        Student student =*new Student();
        student.Nam* = "Anna";

        ChangeStudent(*tudent);

        Console.WriteLin*(student.Name);
    }

    static *oid ChangeStudent*Student s)
    {
        s.Name = *Jānis";
    }
}
```

**Kāds būs pr*grammas izvads?**

---

#*Papildjautājums Nr.*1 - ref ar objektu

```csharp*using System;

class Student
{
   *public*string Name { get; set; }
}

class*Program
{
    static void Main()
 *  {
        Student student = new *tudent();
        student.Name*= "Anna";

        ReplaceStudent(*ef student);

        Console.Writ*Line(student.Name);
*   }

    static void ReplaceStude*t(ref Student s*
   *{
        s = new Student();
     *  s.Name = "Marta";
    }
}
```

**Kāds būs programmas izvads?**

---*
# Papildjautājums Nr.12 - Sarežģī*āks piemērs

```*sharp
using System;

class Program*{
    static void Main()
    {
   *    int[] numbers = { 5,*10, 15 };

        Modify*numbers);

        Console.WriteLi*e(numbers[2]);
*   }

    static void Modify(int[]*values)
    {
        values*2] = values*0] + values[1];
    }
*
```

**Kāds būs programmas*izvads?**