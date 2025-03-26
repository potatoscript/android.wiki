# 🔤🎯 **Variables and Data Types in Android Java** 📚



## 🎯 **What are Variables?**

> A **variable** is like a **container** that stores a value in your app’s memory. You can give the container a name and change the value stored inside it.  

✅ **Why Use Variables?**
- 🎮 **Store Information:** Hold data like numbers, text, or true/false values.  
- 🔄 **Reusability:** Access and modify data easily.  
- 📚 **Data Processing:** Perform operations on the stored data.  

✅ **Analogy:**  
Imagine a **variable** as a 🎁 **gift box** that can store different types of data. You can change what’s inside the box anytime! 🎁  

---

## 📚 **How to Declare a Variable in Java**

```java
dataType variableName = value;
```

✅ **Explanation:**
- 📚 **dataType:** Type of data the variable can store (e.g., int, String, boolean).  
- 🎁 **variableName:** Name of the variable (e.g., age, name, isActive).  
- 🎯 **value:** Initial value assigned to the variable.  

✅ **Example:**
```java
int age = 12;              // Stores an integer value 12
String name = "Lucy";      // Stores a text value "Lucy"
boolean isActive = true;   // Stores true/false value
```

---

## 🎨 **Types of Variables in Java**

Java has **3 types of variables**:
| 📦 Type            | 📝 Description                              |  
|-------------------|--------------------------------------------|  
| 🎯 **Local Variable** | Declared inside a method or block.         |  
| 🌐 **Instance Variable** | Declared inside a class but outside any method. |  
| 🚀 **Static Variable**  | Declared with the `static` keyword. Shared across all instances. |  

---

### 🎯 **1. Local Variable**
- Declared **inside a method** or **block**.  
- Accessible **only within that method/block**.  
```java
public void displayInfo() {
    int age = 10;  // Local variable
    System.out.println("Age: " + age);
}
```

---

### 🌐 **2. Instance Variable**
- Declared **inside a class** but **outside any method**.  
- Available to all class methods.  
```java
public class Student {
    String name = "Lucy";  // Instance variable

    public void showName() {
        System.out.println("Name: " + name);
    }
}
```

---

### 🚀 **3. Static Variable**
- Declared using the `static` keyword.  
- Shared among all objects of the class.  
```java
public class Student {
    static String schoolName = "Sunshine Academy";  // Static variable

    public void showSchool() {
        System.out.println("School: " + schoolName);
    }
}
```

---

## 📚 **What are Data Types?**

> **Data Types** define the type of data that can be stored in a variable.  

✅ **Why Use Data Types?**
- 🎯 **Data Accuracy:** Ensures the right type of data is stored.  
- 🚀 **Memory Efficiency:** Saves space and optimizes performance.  
- 🔒 **Type Safety:** Prevents incorrect data assignments.  

✅ **Analogy:**  
Imagine **data types** as **labels** on your gift boxes 🎁 – each label defines what’s allowed inside!  

---

## 🎨 **Types of Data Types in Java**

Java has **two main types** of data types:
1. 🎯 **Primitive Data Types**  
2. 🌐 **Non-Primitive Data Types**  

---

## 🎯 **1. Primitive Data Types**

> **Primitive Data Types** store simple values directly in memory.  

| 📚 Type   | 📦 Size  | 🎯 Default Value | 📝 Description               |  
|----------|---------|----------------|-----------------------------|  
| `byte`   | 1 byte  | 0              | Small integers               |  
| `short`  | 2 bytes | 0              | Medium-sized integers        |  
| `int`    | 4 bytes | 0              | Standard integers            |  
| `long`   | 8 bytes | 0L             | Large integers               |  
| `float`  | 4 bytes | 0.0f           | Decimal numbers (single precision) |  
| `double` | 8 bytes | 0.0d           | Decimal numbers (double precision) |  
| `char`   | 2 bytes | '\u0000'       | Single character              |  
| `boolean`| 1 bit   | false          | True/false values             |  

---

### 🎮 **Examples of Primitive Data Types:**
```java
byte smallNumber = 5;         // Stores a small integer
short mediumNumber = 300;     // Stores a medium-sized integer
int age = 25;                 // Stores a standard integer
long distance = 9876543210L;  // Stores a large integer

float height = 5.9f;          // Stores a floating-point number
double price = 19.99;         // Stores a double precision number

char grade = 'A';             // Stores a single character
boolean isAndroid = true;     // Stores true/false value
```

---

## 🌐 **2. Non-Primitive Data Types**

> **Non-Primitive Data Types** refer to objects and store complex data.  

✅ **Examples:**
- 🎨 **String:** Stores a sequence of characters.  
- 🧠 **Arrays:** Stores multiple values of the same type.  
- 🚀 **Classes/Objects:** Define complex data structures.  

---

### 🎮 **Examples of Non-Primitive Data Types:**
```java
String name = "Lucy";         // Stores a sequence of characters
int[] numbers = {1, 2, 3, 4}; // Stores multiple integers
Student student = new Student();  // Creates an object
```

---

## 📝 **Variable Naming Rules**

✅ **1. Start with a Letter:**  
- Variable names must begin with a **letter** or **underscore**.  

✅ **2. Case-Sensitive:**  
- `age` and `Age` are treated as different variables.  

✅ **3. No Reserved Words:**  
- Avoid using Java **keywords** as variable names.  

✅ **4. Use Descriptive Names:**  
- Use names that describe the purpose of the variable.  

✅ **Good Examples:**
```java
int studentAge = 12;
String userName = "Lucy";
boolean isRegistered = false;
```

✅ **Bad Examples:**
```java
int a = 12;       // ❌ Avoid short names
String x = "Hi";  // ❌ Unclear purpose
```

---

## 🎮 **Step-by-Step: Declare and Use Variables in Android Java**

✅ **Step 1: Open Your Project**  
- Open your Android project in **Android Studio**.  

✅ **Step 2: Open MainActivity.java**  
- Go to `java → com.example.myfirstapp → MainActivity.java`.  

✅ **Step 3: Declare Variables**  
```java
public class MainActivity extends AppCompatActivity {
    // Instance Variables
    String appName = "My First App";
    int versionCode = 1;
    boolean isUpdated = false;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Local Variable
        int numberOfUsers = 100;
        
        // Using Variables
        System.out.println("App Name: " + appName);
        System.out.println("Version Code: " + versionCode);
        System.out.println("Is Updated: " + isUpdated);
        System.out.println("Number of Users: " + numberOfUsers);
    }
}
```

✅ **Step 4: Run the App**  
- Click **Run ▶️** and observe the output in **Logcat**.  

---

## 🎯 **Common Errors with Variables and How to Fix Them**

### ❗ **1. Variable Not Initialized**
```java
int age;
System.out.println(age);  // ❌ Error: Variable might not be initialized
```
✅ **Fix:**  
```java
int age = 0;
System.out.println(age);  // ✅ Correct
```

---

### ❗ **2. Type Mismatch**
```java
int age = "Hello";  // ❌ Error: Incompatible types
```
✅ **Fix:**  
```java
int age = 25;  // ✅ Correct
```

---

### ❗ **3. Cannot Resolve Symbol**
```java
System.out.println(userName);  // ❌ Error: Variable not declared
```
✅ **Fix:**  
```java
String userName = "Lucy";
System.out.println(userName);  // ✅ Correct
```
