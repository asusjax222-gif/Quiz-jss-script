# 📝 JavaScript Console Quiz Game — README

## 📌 Project Overview

This project is a **simple JavaScript quiz game** that runs entirely in the **browser console**. It uses a predefined set of questions stored in an array, asks the questions using `prompt()`, checks answers, provides instant feedback using `alert()`, and displays the final score at the end.

This assignment demonstrates the fundamentals of **arrays, loops, conditionals, functions, user input**, and **basic I/O** in JavaScript — without using any HTML or DOM manipulation.

---

## 🎯 Objective

Build a basic quiz game in JavaScript that:

* Runs fully in the browser console
* Takes answers using `prompt()`
* Gives feedback using `alert()`
* Uses a loop to display each question
* Validates responses using `toLowerCase()` and `trim()`
* Tracks the score and displays final results

---

## 📘 Learning Outcomes

By completing this assignment, students will be able to:

* Use **arrays**, **loops**, **functions**, and **conditionals** effectively
* Store and manage multiple questions using arrays of objects
* Process user input using `prompt()`, `toLowerCase()`, and `trim()`
* Use `if–else` to compare answers and provide feedback
* Implement a score system using variables
* Run and test JavaScript code in the **browser console**
* Strengthen problem-solving and logical thinking skills

---

## 🧠 Program Requirements (What the Code Must Do)

### ✔️ 1. Questions Array

Create an array named **`quizQuestions`** containing objects with:

```js
{ question: "Your question here?", answer: "correct answer" }
```

### ✔️ 2. Function to Run the Quiz

A function `runQuiz()` should control the entire quiz flow.

### ✔️ 3. Score Variable

Inside the function, initialize:

```js
let score = 0;
```

### ✔️ 4. Loop Through Questions

Use a **for loop** to ask each question from the array.

### ✔️ 5. Prompt for Input

Use:

```js
prompt(quizQuestions[i].question)
```

### ✔️ 6. Normalize Input

Use:

```js
userInput.toLowerCase().trim()
```

### ✔️ 7. Compare Answers

If correct → increase score by 1
If incorrect → show correct answer

### ✔️ 8. Show Final Score

After loop ends, display:

```
Your final score is X out of Y
```

---

## 🖥️ How to Run the Quiz

1. Open any modern browser (Chrome, Edge, Firefox).
2. Press **F12** → go to **Console** tab.
3. Paste the entire quiz code.
4. Press **Enter** to execute it.
5. Answer each prompt as the quiz runs.
6. View your final score at the end.

---

## 📂 Expected Output

* Prompts appear one by one
* Alerts indicate correct/wrong answers
* Final score shown in an alert
* Minimum **5 questions** must be included



# Name: Jayesh Shrivastava
# Course: Btech cse data science
# date: 28 november 2025
# Submitted to: Vishal sir

---


