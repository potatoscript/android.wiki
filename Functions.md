# 🧩🎯 **Functions and Methods in Android Java** 📚



## 🎯 **What are Functions and Methods?**

> A **function** (also called a **method** in Java) is a block of code that performs a specific task when called.  

✅ **Why Use Functions and Methods?**
- 🎮 **Reusability:** Write code once and use it multiple times.  
- 🚀 **Modularity:** Divide complex problems into smaller parts.  
- 🧠 **Readability:** Make code easier to read and maintain.  

✅ **Analogy:**  
Imagine a **function** as a **vending machine** 🍫 – you insert money, press a button, and it gives you the selected item. The vending machine performs a task based on your input, just like a function! 🎯  

---

## 📚 **Basic Structure of a Method in Java**

```java
returnType methodName(parameters) {
    // Code to be executed
    return value;  // (Optional, if returnType is not void)
}
```

✅ **Explanation:**
- 🎯 **returnType:** Type of data the method returns (`int`, `String`, `void`, etc.).  
- 🎁 **methodName:** Name of the method (e.g., `addNumbers`, `showMessage`).  
- 📦 **parameters:** Optional values passed to the method for processing.  
- 🔁 **return value:** The result returned by the method.  

✅ **Example:**
```java
int addNumbers(int a, int b) {
    return a + b;
}
```

---

## 🎮 **Types of Methods in Java**

✅ Java methods are broadly categorized into:
| 🧩 Type              | 🎯 Description                                 |  
|--------------------|---------------------------------------------|  
| 📝 **Predefined Methods** | Built-in methods provided by Java (e.g., `Math.sqrt()`, `System.out.println()`). |  
| 🧠 **User-Defined Methods** | Methods created by the programmer to perform specific tasks. |  

---

## 🎨 **Predefined Methods**

✅ **Predefined methods** are ready-to-use methods provided by Java.

✅ **Examples:**
```java
int maxNumber = Math.max(5, 10);  // Returns the maximum number
System.out.println("Hello, World!");  // Prints text
String upperCase = "hello".toUpperCase();  // Converts text to uppercase
```

✅ **Explanation:**
- `Math.max()` → Returns the greater of two numbers.  
- `System.out.println()` → Prints text to the console.  
- `toUpperCase()` → Converts a string to uppercase.  

---

## 🎨 **User-Defined Methods**

✅ **User-defined methods** are created by the programmer to perform specific tasks.

✅ **Example:**
```java
public void displayMessage() {
    System.out.println("Welcome to Android Programming! 🎯");
}
```

✅ **Explanation:**
- 🎯 `public` → Accessible from anywhere.  
- 🎯 `void` → Does not return any value.  
- 🎯 `displayMessage()` → Method name.  

---

## 🧩 **Types of User-Defined Methods**

Java allows you to create **4 types of methods:**
| 🧠 Type                  | 🎯 Description                                      |  
|-------------------------|-----------------------------------------------------|  
| ⚡ **Method with No Return and No Parameters** | Performs an action without returning a value or taking input. |  
| 🎁 **Method with Return and No Parameters** | Returns a value but takes no input.                        |  
| 🔄 **Method with Parameters and No Return** | Takes input but does not return a value.                  |  
| 🧠 **Method with Parameters and Return** | Takes input and returns a result.                        |  

---

## ⚡ **1. Method with No Return and No Parameters**

```java
public void greet() {
    System.out.println("Hello, Android Developer! 😊");
}
```

✅ **Explanation:**
- `public void` → No return value.  
- `greet()` → Method name.  

✅ **Calling the Method:**
```java
greet();  // Output: Hello, Android Developer! 😊
```

---

## 🎁 **2. Method with Return and No Parameters**

```java
public String getGreeting() {
    return "Welcome to Android Development! 🎉";
}
```

✅ **Explanation:**
- `public String` → Returns a `String` value.  
- `getGreeting()` → Method name.  

✅ **Calling the Method:**
```java
String message = getGreeting();
System.out.println(message);  // Output: Welcome to Android Development! 🎉
```

---

## 🔄 **3. Method with Parameters and No Return**

```java
public void displayAge(int age) {
    System.out.println("Your age is: " + age);
}
```

✅ **Explanation:**
- `public void` → No return value.  
- `displayAge(int age)` → Takes an `int` parameter named `age`.  

✅ **Calling the Method:**
```java
displayAge(12);  // Output: Your age is: 12
```

---

## 🧠 **4. Method with Parameters and Return**

```java
public int addNumbers(int a, int b) {
    return a + b;
}
```

✅ **Explanation:**
- `public int` → Returns an `int` value.  
- `addNumbers(int a, int b)` → Takes two integer parameters `a` and `b`.  

✅ **Calling the Method:**
```java
int sum = addNumbers(5, 7);
System.out.println("Sum: " + sum);  // Output: Sum: 12
```

---

## 🕹️ **How to Call a Method in Java**

✅ To call a method:
```java
methodName();  // For methods without parameters
methodName(argument1, argument2);  // For methods with parameters
```

✅ **Example:**
```java
greet();                   // Calling method without parameters
displayAge(15);             // Calling method with one parameter
int result = addNumbers(4, 6);  // Calling method with return value
System.out.println(result);
```

---

## 🏗️ **Method Overloading**

> **Method Overloading** allows multiple methods to have the **same name** but with **different parameters**.  

✅ **Example:**
```java
public int add(int a, int b) {
    return a + b;
}

public double add(double a, double b) {
    return a + b;
}
```

✅ **Explanation:**
- The method name `add()` is the same, but the parameter types are different.  
- Java automatically calls the appropriate method based on the arguments provided.  

---

## 🎮 **Step-by-Step: Using Methods in Android Java**

✅ **Step 1: Open Your Project**  
- Open your Android project in **Android Studio**.  

✅ **Step 2: Open MainActivity.java**  
- Go to `java → com.example.myfirstapp → MainActivity.java`.  

✅ **Step 3: Create and Use Methods**  
```java
package com.example.myfirstapp;

import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {
    TextView tvResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvResult = findViewById(R.id.tvResult);

        // Call methods
        greetUser();  // Call method without parameters
        int sum = addNumbers(10, 20);  // Call method with return value
        tvResult.setText("Sum: " + sum);
    }

    // Method with no return and no parameters
    public void greetUser() {
        System.out.println("Hello, Android Developer! 😊");
    }

    // Method with parameters and return
    public int addNumbers(int a, int b) {
        return a + b;
    }
}
```

✅ **Step 4: Run the App**  
- Click **Run ▶️** and observe the output in **Logcat** or on the screen.  

---

## ❗ **Common Errors with Methods**

### ❗ **1. Missing Return Statement**
```java
public int getNumber() {
    // ❌ Error: Missing return statement
}
```
✅ **Fix:**
```java
public int getNumber() {
    return 10;
}
```

---

### ❗ **2. Incorrect Parameter Type**
```java
addNumbers(5, "10");  // ❌ Error: Type mismatch
```
✅ **Fix:**
```java
addNumbers(5, 10);  // ✅ Correct
```

---

### ❗ **3. Method Not Found**
```java
greetUser();  // ❌ Error: Cannot find method
```
✅ **Fix:**
- Check for typos in the method name.  
- Ensure the method is defined correctly.  

---

## 🏆 **Summary – Functions and Methods in Android Java**

✅ **Key Takeaways:**
- 🧩 **Methods Reuse Code:** Create and call methods to avoid repetition.  
- 🎮 **4 Types of Methods:** Methods with/without return and parameters.  
- 🚀 **Method Overloading:** Define multiple methods with the same name but different parameters.  
- 🔁 **Predefined and User-Defined Methods:** Use built-in and custom methods to enhance app functionality.  

