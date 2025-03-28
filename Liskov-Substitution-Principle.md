Objects of a derived class must be able to replace objects of the base class without affecting the correctness of the program.  
This means that **a subclass should be able to stand in for a superclass without altering the behavior expected from the superclass**. Violating LSP can lead to unexpected behaviors and bugs.

❌ Violating Liskov Substitution Principle  
Example 1: Rectangle-Square Problem  
Let's consider a _Rectangle_ class and a _Square_ class:  

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }

    public int GetArea()
    {
        return Width * Height;
    }
}
```

Now, let's create a subclass Square:
```csharp
public class Square : Rectangle
{
    public override int Width
    {
        set { base.Width = base.Height = value; }
    }

    public override int Height
    {
        set { base.Width = base.Height = value; }
    }
}

```

Now, let's test it:
```csharp
class Program
{
    static void Main()
    {
        Rectangle rect = new Square();
        rect.Width = 5;
        rect.Height = 10;

        Console.WriteLine($"Expected Area: 5 * 10 = 50, Actual Area: {rect.GetArea()}"); 
        // &#x1f6a8; Problem: The output is not 50, because Square overrides Width and Height incorrectly!
    }
}

```

❌ What’s Wrong?  
A Rectangle allows independent width and height.  
A Square forces width and height to always be equal.  
When substituting a Square for a Rectangle, unexpected behavior occurs.  
The Liskov Substitution Principle is violated.  

✅ Correcting the Violation  
Solution: Use Composition Instead of Inheritance  
Instead of making Square inherit from Rectangle, create a separate IShape interface:  

```csharp
public interface IShape
{
    int GetArea();
}

public class Rectangle : IShape
{
    public int Width { get; set; }
    public int Height { get; set; }

    public int GetArea()
    {
        return Width * Height;
    }
}

public class Square : IShape
{
    public int SideLength { get; set; }

    public int GetArea()
    {
        return SideLength * SideLength;
    }
}

```

Now, usage is correct:
```csharp
class Program
{
    static void Main()
    {
        IShape rect = new Rectangle { Width = 5, Height = 10 };
        IShape square = new Square { SideLength = 5 };

        Console.WriteLine($"Rectangle Area: {rect.GetArea()}"); // ✅ 50
        Console.WriteLine($"Square Area: {square.GetArea()}");   // ✅ 25
    }
}
```

✅ Why is this Better?  
Rectangle and Square now implement a common interface, without breaking LSP.  
They maintain their own independent logic, preventing incorrect behavior.  

Example 2: Throwing Exceptions in a Subclass  
Another common violation of LSP is when a subclass removes functionality from a superclass.  
🚨 Violating LSP

```csharp
public class Bird
{
    public virtual void Fly()
    {
        Console.WriteLine("The bird is flying");
    }
}

public class Penguin : Bird
{
    public override void Fly()
    {
        throw new NotImplementedException("Penguins can't fly!");
    }
}

```

Problem
A Bird is expected to Fly(), but Penguin throws an exception.  
If a function relies on Bird.Fly(), it will crash if a Penguin is used.  
This violates LSP.  

✅ Correct Approach  
Instead of forcing all birds to fly, use an interface-based approach:  

```csharp
public interface IFlyable
{
    void Fly();
}

public class FlyingBird : IFlyable
{
    public void Fly()
    {
        Console.WriteLine("This bird is flying.");
    }
}

public class Penguin
{
    public void Swim()
    {
        Console.WriteLine("Penguin is swimming.");
    }
}

```

✅ Now, LSP is Preserved  
Only birds that can fly implement IFlyable.  
Penguin does not pretend to be something it isn’t.  

![image](https://github.com/user-attachments/assets/c0fceae3-a4ba-4e2a-b628-0443bb70a7d3)

