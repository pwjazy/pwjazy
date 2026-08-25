# Hi, I'm Jon 👋

## 💻 Programming

I studied and continue learning and building projects with:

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

//Simple Weather Predictor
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


//Simple Calculator program 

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
