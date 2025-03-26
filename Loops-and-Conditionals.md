# 🔁🎯 **Loops and Conditionals in Android Java** 📚


## 🎯 **What are Conditionals?**

> **Conditionals** allow you to execute different code blocks depending on whether a condition is true or false.  

✅ **Why Use Conditionals?**
- 🎮 **Decision Making:** Choose between multiple outcomes.  
- 🤖 **Control Program Flow:** Execute specific actions based on conditions.  
- 🧠 **Add Intelligence to Apps:** Create smart apps that respond to user input.  

✅ **Analogy:**  
Imagine you are at a **traffic light** 🚦 – if the light is **green**, you go; if it’s **red**, you stop. Conditionals work the same way! 🎯  

---

## 📚 **Types of Conditional Statements in Java**

✅ Java has **3 main types** of conditional statements:
| 🎯 Type                | 📝 Description                                    |  
|-----------------------|---------------------------------------------------|  
| `if` statement         | Executes code only if the condition is `true`.    |  
| `if-else` statement    | Executes different code based on the condition.   |  
| `switch` statement     | Chooses from multiple options based on a value.  |  

---

## 🎮 **1. The `if` Statement**

```java
if (condition) {
    // Code to execute if condition is true
}
```

✅ **Example:**
```java
int age = 18;
if (age >= 18) {
    System.out.println("You can vote! 🎉");
}
```

✅ **Explanation:**
- If `age` is greater than or equal to 18, the message is printed.  

---

## 🎮 **2. The `if-else` Statement**

```java
if (condition) {
    // Code to execute if condition is true
} else {
    // Code to execute if condition is false
}
```

✅ **Example:**
```java
int age = 16;
if (age >= 18) {
    System.out.println("You can vote! 🎉");
} else {
    System.out.println("You are too young to vote. 😢");
}
```

✅ **Explanation:**
- If `age` is less than 18, the second message is displayed.  

---

## 🎮 **3. The `if-else-if` Ladder**

```java
if (condition1) {
    // Code to execute if condition1 is true
} else if (condition2) {
    // Code to execute if condition2 is true
} else {
    // Code to execute if all conditions are false
}
```

✅ **Example:**
```java
int marks = 85;
if (marks >= 90) {
    System.out.println("Grade: A+ 🎯");
} else if (marks >= 80) {
    System.out.println("Grade: A 😎");
} else if (marks >= 70) {
    System.out.println("Grade: B 😊");
} else {
    System.out.println("Grade: C 😢");
}
```

✅ **Explanation:**
- The code checks for multiple conditions and executes the appropriate block.  

---

## 🎮 **4. The `switch` Statement**

> The `switch` statement checks the value of a variable and executes different code blocks based on that value.  

```java
switch (expression) {
    case value1:
        // Code to execute if expression == value1
        break;
    case value2:
        // Code to execute if expression == value2
        break;
    default:
        // Code to execute if no match is found
}
```

✅ **Example:**
```java
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Invalid day");
}
```

✅ **Explanation:**
- If `day` equals 3, it prints **“Wednesday”**.  

---

## 🔁 **What are Loops?**

> **Loops** allow you to execute a block of code repeatedly until a certain condition is met.  

✅ **Why Use Loops?**
- 🔄 **Automate Repeated Tasks:** Avoid writing repetitive code.  
- 🚀 **Process Large Data Sets:** Work with arrays and lists efficiently.  
- 🕹️ **Create Dynamic UI Elements:** Add items dynamically.  

✅ **Analogy:**  
Loops are like a **playlist** 🎧 – it keeps repeating songs until you hit stop!  

---

## 📚 **Types of Loops in Java**

✅ Java has **3 main types** of loops:
| 🔁 Type               | 📝 Description                                    |  
|----------------------|---------------------------------------------------|  
| `for` loop            | Repeats a block of code a fixed number of times. |  
| `while` loop          | Repeats code while a condition is true.          |  
| `do-while` loop       | Similar to `while` loop but runs at least once.  |  

---

## 🎮 **1. The `for` Loop**

```java
for (initialization; condition; increment/decrement) {
    // Code to execute in each iteration
}
```

✅ **Example:**
```java
for (int i = 1; i <= 5; i++) {
    System.out.println("Count: " + i);
}
```

✅ **Explanation:**
- ✅ `int i = 1;` → Start with 1.  
- ✅ `i <= 5;` → Run loop while `i` is less than or equal to 5.  
- ✅ `i++` → Increment `i` by 1 after each loop.  

---

## 🎮 **2. The `while` Loop**

```java
while (condition) {
    // Code to execute while condition is true
}
```

✅ **Example:**
```java
int i = 1;
while (i <= 5) {
    System.out.println("Count: " + i);
    i++;
}
```

✅ **Explanation:**
- ✅ `i <= 5` → The loop runs as long as `i` is less than or equal to 5.  

---

## 🎮 **3. The `do-while` Loop**

```java
do {
    // Code to execute at least once
} while (condition);
```

✅ **Example:**
```java
int i = 1;
do {
    System.out.println("Count: " + i);
    i++;
} while (i <= 5);
```

✅ **Explanation:**
- ✅ The loop executes **at least once** even if the condition is `false` initially.  

---

## 🔥 **Break and Continue Statements**

### 🚨 **1. The `break` Statement**
- Exits the loop immediately when encountered.  
```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        break;  // Stop when i = 3
    }
    System.out.println("Count: " + i);
}
```
✅ **Output:**
```
Count: 1
Count: 2
```

---

### 🔁 **2. The `continue` Statement**
- Skips the current iteration and moves to the next one.  
```java
for (int i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;  // Skip when i = 3
    }
    System.out.println("Count: " + i);
}
```
✅ **Output:**
```
Count: 1
Count: 2
Count: 4
Count: 5
```

---

## 🎮 **Step-by-Step: Using Loops and Conditionals in Android Java**

✅ **Step 1: Open Your Project**  
- Open your Android project in **Android Studio**.  

✅ **Step 2: Open MainActivity.java**  
- Go to `java → com.example.myfirstapp → MainActivity.java`.  

✅ **Step 3: Add Loop and Conditional Code**  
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

        // Using Loops and Conditionals
        StringBuilder result = new StringBuilder();
        for (int i = 1; i <= 5; i++) {
            if (i == 3) {
                result.append("Skipping 3! ❌\n");
                continue;
            }
            result.append("Count: ").append(i).append(" ✅\n");
        }

        tvResult.setText(result.toString());
    }
}
```

✅ **Step 4: Run the App**  
- Click **Run ▶️** and observe the output in **Logcat** or on the screen.  

---

## ❗ **Common Errors with Loops and Conditionals**

### ❗ **1. Infinite Loop**
```java
while (true) {
    System.out.println("Hello!");  // ❌ Never stops!
}
```
✅ **Fix:**  
- Add a condition or `break` statement to stop the loop.

---

### ❗ **2. Missing `break` in Switch**
```java
switch (day) {
    case 1:
        System.out.println("Monday");
    case 2:
        System.out.println("Tuesday");
        break;
}
```
✅ **Fix:**  
- Add `break` to stop execution after each case.

---

### ❗ **3. Incorrect Loop Condition**
```java
for (int i = 1; i > 5; i++) {
    System.out.println("Count: " + i);  // ❌ Loop never runs
}
```
✅ **Fix:**  
- Ensure the condition is valid for the loop to run.  

