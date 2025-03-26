# 📚 **Object-Oriented Programming (OOP) Basics in Java for Android** 🚀  



## 🎯 **What is Object-Oriented Programming (OOP)?**  

> **OOP is a way of organizing code by modeling real-world objects.**  

✅ **Why Use OOP in Android Development?**  
- 🏗️ **Organized Code:** Makes projects easier to manage.  
- 🔁 **Code Reusability:** Write once, reuse multiple times.  
- 📦 **Encapsulation:** Protects data by controlling access.  
- 🧩 **Abstraction:** Hides complex logic behind simple interfaces.  
- 🏎️ **Polymorphism:** One function, multiple behaviors.  
- 🌳 **Inheritance:** Share properties and methods across classes.  

✅ **Analogy:**  
Think of **OOP as building a car 🚗.** The **Car** is an **object**, with **properties** like color, speed, and brand, and **methods** like start(), drive(), and stop(). Different cars share the same structure but have unique features—just like classes and objects in OOP!  

---

## 🧩 **Key Concepts of OOP**
| 💡 Concept   | 🎯 Description |
|-------------|----------------------------------------------------|
| **Class** | A blueprint/template for creating objects. |
| **Object** | A real-world instance of a class. |
| **Encapsulation** | Hiding data and exposing only necessary details. |
| **Abstraction** | Hiding complex logic and exposing simple functionality. |
| **Inheritance** | One class acquires properties of another class. |
| **Polymorphism** | A single function behaves differently based on context. |

---

## 🔥 **1. Classes and Objects in Java**
A **class** is a template, and an **object** is an actual instance of that template.  

✅ **Example: Creating a Class & Object**
```java
// Defining a class
class Car {
    // Properties (fields/variables)
    String brand;
    int speed;

    // Constructor
    Car(String brand, int speed) {
        this.brand = brand;
        this.speed = speed;
    }

    // Method (Function)
    void drive() {
        System.out.println(brand + " is driving at " + speed + " km/h.");
    }
}

// Using the class
public class Main {
    public static void main(String[] args) {
        // Creating objects
        Car car1 = new Car("Toyota", 120);
        Car car2 = new Car("Honda", 100);

        // Calling method
        car1.drive();  // Output: Toyota is driving at 120 km/h.
        car2.drive();  // Output: Honda is driving at 100 km/h.
    }
}
```

✅ **Explanation:**
- 🏗️ `Car` → Class (blueprint).  
- 🎯 `brand`, `speed` → Properties.  
- 🛠️ `drive()` → Method.  
- 🚗 `car1`, `car2` → Objects (instances of `Car`).  

---

## 🔐 **2. Encapsulation (Data Protection)**
Encapsulation **hides data** and allows controlled access using `getters` and `setters`.  

✅ **Example:**
```java
class BankAccount {
    private double balance;  // Private variable

    // Constructor
    BankAccount(double initialBalance) {
        balance = initialBalance;
    }

    // Getter method (Access balance)
    public double getBalance() {
        return balance;
    }

    // Setter method (Modify balance)
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount myAccount = new BankAccount(5000);
        System.out.println("Balance: $" + myAccount.getBalance());  // Output: Balance: $5000

        myAccount.deposit(1000);
        System.out.println("New Balance: $" + myAccount.getBalance());  // Output: New Balance: $6000
    }
}
```

✅ **Why use encapsulation?**
- **Protects sensitive data** (`balance` is `private`).  
- **Controlled access** through `getBalance()` and `deposit()`.  

---

## 🔥 **3. Inheritance (Reusing Code)**
Inheritance **allows one class to inherit properties & methods from another**.  

✅ **Example:**
```java
// Parent class (Superclass)
class Animal {
    void makeSound() {
        System.out.println("Animal makes a sound");
    }
}

// Child class (Subclass)
class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks! 🐶");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog();
        myDog.makeSound();  // Output: Animal makes a sound
        myDog.bark();  // Output: Dog barks! 🐶
    }
}
```

✅ **Why use inheritance?**
- Reduces code duplication.  
- Allows code reuse in multiple classes.  

---

## 🎭 **4. Polymorphism (Multiple Behaviors)**
Polymorphism **allows the same method to behave differently**.  

✅ **Example: Method Overriding**
```java
class Animal {
    void makeSound() {
        System.out.println("Animal makes a sound");
    }
}

class Cat extends Animal {
    // Overriding the parent method
    @Override
    void makeSound() {
        System.out.println("Cat meows! 🐱");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal myAnimal = new Cat();
        myAnimal.makeSound();  // Output: Cat meows! 🐱
    }
}
```

✅ **Why use polymorphism?**
- Allows different objects to **respond to the same method** differently.  

---

## 🏗 **Using OOP in Android Development**
Android apps use **OOP principles** everywhere! 🎯  

✅ **Example: Using OOP in Android**
```java
public class MainActivity extends AppCompatActivity {  // Inheritance
    private TextView myTextView;  // Encapsulation

    @Override
    protected void onCreate(Bundle savedInstanceState) {  // Method Overriding
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        myTextView = findViewById(R.id.textView);
        myTextView.setText("Hello, Android OOP! 🎯");
    }
}
```

✅ **Where is OOP used in Android?**
- **Activity & Fragment classes** (Inheritance)  
- **Views & UI components** (Encapsulation)  
- **Adapters & Listeners** (Polymorphism)  
- **Database models** (Encapsulation & Abstraction)  

---

## 🎯 **Summary – Mastering OOP in Android Java**
| 🔥 Concept | ✅ Key Takeaway |
|-----------|---------------|
| **Class & Object** | Blueprint vs. real-world instance. |
| **Encapsulation** | Protects data with getters/setters. |
| **Inheritance** | Allows reusing parent class properties. |
| **Polymorphism** | One method, multiple behaviors. |

