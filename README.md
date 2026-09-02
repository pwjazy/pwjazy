# Hi, I'm Jon 👋

## 💻 Programming

I studied and continue learning and building projects with AI and:

- Swift
- C++
- Python
- SQL
- zsh
- Git & GitHub
- C# 
- SwiftUI
- macOS
- Xcode
## 🎓 Certifications

Codecademy: C++, Swift, Python, C#, AI

Self taught schooling: C++, Swift, Python, C#, AI, Xcode, SwiftUI(Apps/Video games), XML, SQL, macOS

## 🚀 Projects

My programming projects will be listed here.

//Simple C++ Weather Predictor
#include <iostream>
using namespace std;

int main() {
    // Variables for last 3 days
    double temp1, temp2, temp3;
    double hum1, hum2, hum3;
    double pres1, pres2, pres3;

    // Input temperatures
    cout << "Enter temperatures for the last 3 days:\n";
    cin >> temp1 >> temp2 >> temp3;

    // Input humidity
    cout << "Enter humidity percentages for the last 3 days:\n";
    cin >> hum1 >> hum2 >> hum3;

    // Input pressure
    cout << "Enter pressure values for the last 3 days:\n";
    cin >> pres1 >> pres2 >> pres3;

    // Calculate trends
    double tempTrend = temp3 - temp2;
    double humTrend = hum3 - hum2;
    double presTrend = pres3 - pres2;

    // Predict next day's temperature
    double predictedTemp = temp3 + tempTrend;

    // Determine weather outcome
    string weather;

    if (presTrend < 0 && humTrend > 0) {
        weather = "Rain likely";
    } else if (presTrend > 0 && humTrend < 0) {
        weather = "Clear skies";
    } else {
        weather = "Cloudy conditions";
    }

    // Output results
    cout << "\n--- Weather Prediction ---\n";
    cout << "Predicted temperature: " << predictedTemp << endl;
    cout << "Expected weather: " << weather << endl;

    return 0;
}


//Simple C++ Calculator program 

#include <iostream>
using namespace std;

int main()
{
    cout << "Please enter expression (we can handle +, -, *, and /)\n";
    cout << "add an x to end expression (e.g., 1+2*3x): ";
    int lval = 0;
    int rval = 0;

    if (!(cin >> lval)) {
        cerr << "no first operand\n";
        return 1;
    }

    for (char op; cin >> op; ) {
        if (op == 'x') {                                 // terminate and print result
            cout << "Result: " << lval << '\n';
            return 0;
        }

        if (!(cin >> rval)) {
            cerr << "no second operand\n";
            return 1;
        }

        switch (op) {
            case '+': lval += rval; break;
            case '-': lval -= rval; break;
            case '*': lval *= rval; break;
            case '/':
                if (rval == 0) {
                    cerr << "division by zero\n";
                    return 1;
                }
                lval /= rval;
                break;
            default:
                cerr << "bad operator: " << op << '\n';
                return 1;
        }
    }

    cerr << "bad expression\n";
    return 1;
}


#simple Python financial documenter

import json
import os


# ----------------------------------------
# Store expenses
# ----------------------------------------

expenses = []


# ----------------------------------------
# Add an expense
# ----------------------------------------

def add_expense():
    print("\n--- Add Expense ---")

    description = input("Enter description: ").strip()

    if not description:
        print("Description cannot be empty.")
        return

    category = input("Enter category: ").strip()

    if not category:
        print("Category cannot be empty.")
        return

    while True:
        try:
            amount = float(input("Enter amount: $"))

            if amount <= 0:
                print("Amount must be greater than zero.")
                continue

            break

        except ValueError:
            print("Please enter a valid number.")

    expense = {
        "description": description,
        "category": category,
        "amount": amount
    }

    expenses.append(expense)

    print("\nExpense added successfully!")


# ----------------------------------------
# View expenses
# ----------------------------------------

def view_expenses():
    print("\n--- All Expenses ---")

    if not expenses:
        print("No expenses have been entered.")
        return

    for number, expense in enumerate(expenses, start=1):
        print(
            f"{number}. "
            f"{expense['description']} | "
            f"{expense['category']} | "
            f"${expense['amount']:.2f}"
        )


# ----------------------------------------
# Calculate total spending
# ----------------------------------------

def calculate_total():
    print("\n--- Total Spending ---")

    if not expenses:
        print("No expenses have been entered.")
        return

    total = sum(expense["amount"] for expense in expenses)

    print(f"Total spending: ${total:.2f}")


# ----------------------------------------
# Spending by category
# ----------------------------------------

def spending_by_category():
    print("\n--- Spending by Category ---")

    if not expenses:
        print("No expenses have been entered.")
        return

    categories = {}

    for expense in expenses:

        category = expense["category"]
        amount = expense["amount"]

        if category in categories:
            categories[category] += amount
        else:
            categories[category] = amount

    for category, amount in categories.items():
        print(f"{category}: ${amount:.2f}")


# ----------------------------------------
# Find largest expense
# ----------------------------------------

def largest_expense():
    print("\n--- Largest Expense ---")

    if not expenses:
        print("No expenses have been entered.")
        return

    largest = max(expenses, key=lambda expense: expense["amount"])

    print(f"Description: {largest['description']}")
    print(f"Category:    {largest['category']}")
    print(f"Amount:      ${largest['amount']:.2f}")


# ----------------------------------------
# Save expenses
# ----------------------------------------

def save_expenses():
    filename = "expenses.json"

    try:
        with open(filename, "w") as file:
            json.dump(expenses, file, indent=4)

        print(f"\nExpenses saved to {filename}")

    except OSError as error:
        print(f"Could not save expenses: {error}")


# ----------------------------------------
# Load expenses
# ----------------------------------------

def load_expenses():
    global expenses

    filename = "expenses.json"

    if not os.path.exists(filename):
        print("\nNo saved expense file was found.")
        return

    try:
        with open(filename, "r") as file:
            expenses = json.load(file)

        print(f"\nExpenses loaded from {filename}")

    except (OSError, json.JSONDecodeError) as error:
        print(f"Could not load expenses: {error}")


# ----------------------------------------
# Main menu
# ----------------------------------------

def show_menu():

    while True:

        print("\n")
        print("========================================")
        print("       PYTHON PERSONAL FINANCE")
        print("             ANALYZER")
        print("========================================")

        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Calculate Total Spending")
        print("4. Spending by Category")
        print("5. Find Largest Expense")
        print("6. Save Expenses")
        print("7. Load Expenses")
        print("8. Exit")

        choice = input("\nChoose an option: ").strip()

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            calculate_total()

        elif choice == "4":
            spending_by_category()

        elif choice == "5":
            largest_expense()

        elif choice == "6":
            save_expenses()

        elif choice == "7":
            load_expenses()

        elif choice == "8":
            print("\nThank you for using Personal Finance Analyzer!")
            break

        else:
            print("\nInvalid choice. Please select 1-8.")


# ----------------------------------------
# Start the program
# ----------------------------------------

show_menu()
