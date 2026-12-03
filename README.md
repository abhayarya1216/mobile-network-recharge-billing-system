# mobile-network-recharge-billing-system# 📱 Mobile Network Recharge Billing System Using Python

## 📌 Project Overview

The **Mobile Network Recharge Billing System** is a simple Python-based project developed using conditional flow control statements such as `if`, `elif`, and `else`.

This program allows users to select a mobile network (Jio or Airtel), choose a suitable data recharge plan, and calculate the total recharge bill according to the selected plan.

The main purpose of this project is to understand and implement Python conditional statements in a real-world billing scenario.

## 🎯 Project Objectives

- To understand Python conditional flow control statements.
- To implement `if`, `elif`, and `else` statements.
- To create a simple mobile recharge billing system.
- To take user input using the `input()` function.
- To calculate recharge amounts based on selected plans.
- To understand decision-making in Python programming.

## ✨ Features

- **Network Selection:** Users can choose between Jio and Airtel.
- **Multiple Recharge Plans:** Five different data recharge options are available for each network.
- **Automatic Bill Calculation:** The program calculates the recharge amount based on the selected plan.
- **Validity Information:** Displays the validity period of the selected recharge plan.
- **Invalid Input Handling:** Displays error messages for incorrect network names or plan selections.
- **Conditional Statements:** Uses nested `if`, `elif`, and `else` statements to control program flow.

## 📋 Available Recharge Plans

### Jio Recharge Plans

| Option | Data | Validity | Amount |
|---|---|---|---|
| 1 | 10 GB | 28 Days | ₹200 |
| 2 | 15 GB | 24 Days | ₹300* |
| 3 | 30 GB | 30 Days | ₹450 |
| 4 | 40 GB | 28 Days | ₹400 |
| 5 | 50 GB | 2 Months | ₹500 |

### Airtel Recharge Plans

| Option | Data | Validity | Amount |
|---|---|---|---|
| 1 | 10 GB | 24 Days | ₹200 |
| 2 | 15 GB | 20 Days | ₹300 |
| 3 | 30 GB | 28 Days | ₹450 |
| 4 | 40 GB | 28 Days | ₹400 |
| 5 | 50 GB | 1 Month | ₹500 |

*Note: The Jio option 2 amount is the intended calculation (15 × 20 = ₹300). The current notebook contains a comparison operator (`==`) instead of an assignment operator (`=`) in this option, which should be corrected for proper execution.*

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Platform:** Jupyter Notebook
- **Concepts Used:**
  - Variables
  - User Input (`input()`)
  - Type Conversion (`int()`)
  - Conditional Statements (`if`, `elif`, `else`)
  - Nested Conditional Statements
  - Arithmetic Operators
  - String Methods (`lower()`)
  - Formatted Strings (f-strings)

## ⚙️ How the Program Works

1. The program asks the user to select a mobile network: Jio or Airtel.
2. It checks the selected network using an `if` condition.
3. Based on the selected network, it displays five recharge plans.
4. The user enters a plan number.
5. The program uses nested `if-elif-else` conditions to identify the selected plan.
6. It calculates the total recharge amount.
7. Finally, it displays the bill amount and plan validity.
8. If the user enters an incorrect network or plan option, an appropriate error message is displayed.

## 💻 How to Run the Project

**Step 1:** Clone this repository.

```bash
git clone https://github.com/your-username/your-repository-name.git
```

**Step 2:** Open the project folder.

**Step 3:** Open the Jupyter Notebook file:

`Mobile_Network_Recharge_Billing_System.ipynb`

**Step 4:** Run the notebook cells.

**Step 5:** Enter your preferred mobile network and recharge plan when prompted.

## 📷 Sample Output

```text
choose network: jio/airtel

1- 10 gb for 28 days
2- 15 gb for 24 days
3- 30 gb for 30 days
4- 40 gb 28 days
5- 50 gb 2 month

choose your plan option:- 1

total bill amount:-200 validity 28 days
```

## 📚 Learning Outcomes

Through this project, I learned:

- How conditional statements work in Python.
- How to implement nested decision-making logic.
- How to accept and process user input.
- How to perform basic billing calculations.
- How to handle invalid user choices using `else` statements.
- How Python programming concepts can be applied to practical applications.

## 🚀 Future Improvements

- Add more mobile network operators.
- Include unlimited data and calling recharge plans.
- Add customer details and mobile number verification.
- Generate a detailed billing receipt.
- Add a graphical user interface (GUI).
- Implement loops to allow multiple recharges.

## 👨‍💻 Author

**Your Name**

Python Programming Learner

## ⭐ Conclusion

This project demonstrates the practical implementation of Python conditional flow control statements through a simple mobile network recharge billing system. It is a beginner-friendly project that helps build a strong foundation in Python programming and logical decision-making.

If you find this project useful, don't forget to give this repository a ⭐ star!
