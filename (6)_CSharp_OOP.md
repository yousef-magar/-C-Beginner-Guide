# **⭐ C# Complete Guide — Basics to OOP **

## -----------------------------------------

# **1. Pass by Value vs Pass by Reference (`ref`)**

## -----------------------------------------

### **📌 Pass by Value**

**The method receives a copy of the variable.
So changing it inside the method does NOT affect the original value.**

```csharp
string first = "Alice";
string second = "Bob";

void RenameEmployees(string emp1, string emp2)
{
    emp1 = "Esraa";
    emp2 = "Yousef";
    Console.WriteLine($"Inside: {emp1}, {emp2}");
}

RenameEmployees(first, second);
Console.WriteLine($"Outside: {first}, {second}");
```

✔ Inside the method → values change
❌ Outside → original values stay the same

---

### **📌 Pass by Reference (ref)**

**The method receives the ACTUAL variable, not a copy.**

```csharp
string first = "Alice";
string second = "Bob";

void RenameEmployees(ref string emp1, ref string emp2)
{
    emp1 = "Esraa";
    emp2 = "Yousef";
}

RenameEmployees(ref first, ref second);
Console.WriteLine($"Outside: {first}, {second}");
```

✔ Changes inside affect the original variables.

---

## -----------------------------------------

# **2. Method Overloading**

## -----------------------------------------

Same method name, different parameters.

```csharp
void WelcomeMSG()
{
    Console.WriteLine("Welcome");
}

void WelcomeMSG(string name)
{
    Console.WriteLine($"Welcome {name}");
}
```

---

## -----------------------------------------

# **3. Optional Parameters**

## -----------------------------------------

```csharp
void DisplayPlayer(int number, string name, string country = "")
{
    Console.WriteLine($"{number} - {name} - {country}");
}

DisplayPlayer(10, "Ahmed");
DisplayPlayer(27, "Yousef", "Egypt");
DisplayPlayer(name: "Ali", number: 5);
```

---

## -----------------------------------------

# **4. Classes & Objects**

## -----------------------------------------

### **🔹 Class = blueprint**

### **🔹 Object = instance from the class**

```csharp
class Person
{
    string firstName; // private variable

    public string FirstName  // Property
    {
        get => firstName;
        set => firstName = value;
    }

    public string LastName { get; set; } // Auto Property
}

Person p = new Person();
p.FirstName = "Yousef";
```

---

## -----------------------------------------

# **5. BankAccount Example (Encapsulation + Methods)**

## -----------------------------------------

```csharp
class BankAccount
{
    public string BankName { get; set; }
    public string AccountNumber { get; set; }
    public decimal Balance { get; set; }

    public void Deposit(decimal amount)
    {
        Balance += amount;
        Console.WriteLine($"Deposited {amount}. New Balance = {Balance}");
    }

    public void Withdraw(decimal amount)
    {
        if (Balance < amount)
            Console.WriteLine("Invalid Transaction");
        else
        {
            Balance -= amount;
            Console.WriteLine($"Withdrawn {amount}. New Balance = {Balance}");
        }
    }
}
```

---

## -----------------------------------------

# **6. Constructors**

## -----------------------------------------

### **📌 Default Constructor**

Runs automatically when creating the object.

```csharp
class Enemy
{
    public Enemy()
    {
        Console.WriteLine("Enemy Created");
    }
}
```

---

### **📌 Parameterized Constructor**

```csharp
class Enemy
{
    public int Id;
    public string Name;

    public Enemy(int id, string name)
    {
        Id = id;
        Name = name;
    }
}
```

---

### **📌 Copy Constructor**

```csharp
class Enemy
{
    public int Id;
    public string Name;

    public Enemy(Enemy e)
    {
        Id = e.Id;
        Name = e.Name;
    }
}
```

---

### **📌 Private Constructor**

To prevent creating objects normally.

```csharp
class Counter
{
    public static int Count;

    private Counter() { }

    public static Counter CreateInstance()
    {
        Count++;
        return new Counter();
    }
}
```

---

### **📌 Static Constructor**

Runs ONCE before any object is created.

---

## -----------------------------------------

# **7. Static Methods & Static Classes**

## -----------------------------------------

```csharp
static class Company
{
    public static string Name = "TechZone";

    public static int EstablishedYear()
    {
        return 2024;
    }
}
```

✔ Cannot create an object
✔ Contains ONLY static members
✔ Cannot be inherited

---

## -----------------------------------------

# **8. Extension Methods**

## -----------------------------------------

Add new methods to existing types.

```csharp
static class NumberExtensions
{
    public static bool IsGreater(this int number, int other)
    {
        return number > other;
    }
}

int x = 10;
Console.WriteLine(x.IsGreater(5));
```

---

## -----------------------------------------

# **9. Recursion**

## -----------------------------------------

```csharp
int Factorial(int n)
{
    if (n == 0) return 1;
    return n * Factorial(n - 1);
}
```

---

## -----------------------------------------

# **10. Inheritance**

## -----------------------------------------

```csharp
class Animal
{
    public void Eat() { }
}

class Dog : Animal
{
    public void Bark() { }
}
```

✔ Dog inherits Eat()

---

## -----------------------------------------

# **11. Encapsulation + Access Modifiers**

## -----------------------------------------

| Modifier  | Access                |
| --------- | --------------------- |
| public    | Everywhere            |
| private   | Inside class only     |
| protected | Class + child classes |
| internal  | Same project          |

---

## -----------------------------------------

# **12. Polymorphism (Overriding)**

## -----------------------------------------

```csharp
class Shape
{
    public virtual void Draw() => Console.WriteLine("Shape");
}

class Circle : Shape
{
    public override void Draw() => Console.WriteLine("Circle");
}
```

---

## -----------------------------------------

# **13. Abstraction**

## -----------------------------------------

```csharp
abstract class Shape
{
    public abstract void Draw();
    public void Hello() => Console.WriteLine("Hello!");
}

class Line : Shape
{
    public override void Draw() => Console.WriteLine("Drawing Line");
}
```

---

## -----------------------------------------

# **14. Sealed Class**

## -----------------------------------------

```csharp
sealed class Animal { }
```

✔ Cannot be inherited.

---

## -----------------------------------------

# **15. Nested Class**

## -----------------------------------------

```csharp
class Animal
{
    public class Dog { }
}
```

---

## -----------------------------------------

# **16. Interfaces**

## -----------------------------------------

```csharp
interface ICar
{
    void StartEngine();
    void StopEngine();
}

class Car : ICar
{
    public void StartEngine() { }
    public void StopEngine() { }
}
```

---

## -----------------------------------------

# **17. Enum**

## -----------------------------------------

```csharp
enum Days { Sun, Mon, Tue, Wed, Thu, Fri, Sat }
```

---

## -----------------------------------------

# **18. `this` Keyword**

## -----------------------------------------

Used to access class fields.

```csharp
class Employee
{
    public string Name;

    public Employee(string Name)
    {
        this.Name = Name;
    }
}
```

---

## -----------------------------------------

# **19. Exception Handling**

## -----------------------------------------

```csharp
try
{
    int x = 0;
    int result = 10 / x;
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    Console.WriteLine("Done!");
}
```

---

## -----------------------------------------

# **20. Custom Exceptions**

## -----------------------------------------

```csharp
class DatabaseNotFoundException : ApplicationException
{
    public DatabaseNotFoundException(string msg) : base(msg) { }
}
```

