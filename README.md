# Smartlaudry-
UTM Foundation of programming Final year project
#include <iostream>
#include <fstream>
#include <iomanip>
#include <string>
using namespace std;

// Function 1: Calculate base price using switch
double calcPrice(char serviceCode, int loads) {
    double pricePerLoad = 0.0;

    switch (serviceCode) {
        case 'W':
            pricePerLoad = 6.00;
            break;
        case 'D':
            pricePerLoad = 5.00;
            break;
        case 'X': // represents WD internally
            pricePerLoad = 10.00;
            break;
        default:
            pricePerLoad = 0.0;
            break;
    }

    double totalPrice = pricePerLoad * loads;
    return totalPrice;
}

// Function 2: Add detergent cost (only for D / WD) and apply 6% tax
double addExtra(double totalPrice, int loads, char serviceCode) {
    char addDetergent;
    double detergentCost = 0.0;

    // Detergent option only relevant for Washing (W) or Wash & Dry (X)
    // Drying-only (D) does NOT offer detergent
    if (serviceCode == 'W' || serviceCode == 'X') {
        cout << "Add detergent? (Y/N): ";
        cin >> addDetergent;

        if (addDetergent == 'Y' || addDetergent == 'y') {
            detergentCost = 1.50 * loads;
        }
    }

    double subtotal = totalPrice + detergentCost;
    double tax = subtotal * 0.06;
    double finalTotal = subtotal + tax;

    return finalTotal;
}

// Function 3: Print receipt - writes to BOTH customer copy and owner copy files
// Both files opened in ios::app so previous receipts are never overwritten
void printReceipt(string serviceName, int loads, string phoneNumber, double totalPrice) {

    // ---- Customer copy ----
    ofstream customerFile;
    customerFile.open("customer_receipt.txt", ios::app);

    if (!customerFile) {
        cout << "Error: Could not open customer receipt file." << endl;
        return;
    }

    customerFile << "====== SmartLaundry Receipt (Customer Copy) ======" << endl;
    customerFile << "Phone Number: " << phoneNumber << endl;
    customerFile << "Service: " << serviceName << endl;
    customerFile << "Loads: " << loads << endl;
    customerFile << fixed << setprecision(2);
    customerFile << "Total Price (RM): " << totalPrice << endl;
    customerFile << "===================================" << endl << endl;
    customerFile.close();

    // ---- Owner copy ----
    ofstream ownerFile;
    ownerFile.open("owner_receipt.txt", ios::app);

    if (!ownerFile) {
        cout << "Error: Could not open owner receipt file." << endl;
        return;
    }

    ownerFile << "====== SmartLaundry Receipt (Owner Copy) ======" << endl;
    ownerFile << "Phone Number: " << phoneNumber << endl;
    ownerFile << "Service: " << serviceName << endl;
    ownerFile << "Loads: " << loads << endl;
    ownerFile << fixed << setprecision(2);
    ownerFile << "Total Price (RM): " << totalPrice << endl;
    ownerFile << "===================================" << endl << endl;
    ownerFile.close();

    cout << "Receipt saved (1 customer copy + 1 owner copy)." << endl;
}

// Function 4: main
int main() {
    int loads;
    char nextCustomer;

    do {
        // Display menu
        cout << "\n====== SmartLaundry Service ======" << endl;
        cout << "W  - Washing (RM6.00)" << endl;
        cout << "D  - Drying (RM5.00)" << endl;
        cout << "WD - Wash & Dry (RM10.00)" << endl;

        // Get customer phone number
        string phoneNumber;
        cout << "Enter Phone Number: ";
        cin >> phoneNumber;

        // Get service code (handle "WD" as two characters)
        cout << "Enter Service Code: ";
        string codeInput;
        cin >> codeInput;

        char actualCode;
        string serviceName;

        if (codeInput == "W" || codeInput == "w") {
            actualCode = 'W';
            serviceName = "Washing";
        }
        else if (codeInput == "D" || codeInput == "d") {
            actualCode = 'D';
            serviceName = "Drying";
        }
        else if (codeInput == "WD" || codeInput == "wd") {
            actualCode = 'X'; // internal code for Wash & Dry
            serviceName = "Wash & Dry";
        }
        else {
            cout << "Invalid service code! Please try again." << endl;
            continue; // skip to next loop iteration
        }

        // Get number of loads
        cout << "Enter Number of Loads: ";
        cin >> loads;

        if (loads <= 0) {
            cout << "Invalid number of loads! Please try again." << endl;
            continue;
        }

        // Call Function 1: calculate base price
        double basePrice = calcPrice(actualCode, loads);

        // Call Function 2: add extras and tax (detergent skipped automatically for W)
        double finalPrice = addExtra(basePrice, loads, actualCode);

        // Display total
        cout << fixed << setprecision(2);
        cout << "Total Price: RM " << finalPrice << endl;

        // Call Function 3: save receipt (customer + owner copies)
        printReceipt(serviceName, loads, phoneNumber, finalPrice);

        // Ask if there's another customer
        cout << "\nNext customer? (Y/N): ";
        cin >> nextCustomer;

    } while (nextCustomer == 'Y' || nextCustomer == 'y');

    cout << "\nThank you for using SmartLaundry System!" << endl;

    return 0;
}
