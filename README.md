# Simple-Bank-Account-
This project demonstrates a basic Bank Account system in Java using OOP concepts. It allows a user to deposit or withdraw money, and shows the updated account balance after each transaction.
import java.util.Scanner;

// Bank Account Class
class BankAccount {
    double balance = 1000; // Initial Balance

    // Method to deposit money
    void deposit(double amount) {
        balance += amount;
        System.out.println("✅ Deposited: " + amount);
    }

    // Method to withdraw money
    void withdraw(double amount) {
        if (amount <= balance) {
            balance -= amount;
            System.out.println("✅ Withdrawn: " + amount);
        } else {
            System.out.println("⚠️ Insufficient Balance!");
        }
    }

    // Method to show current balance
    void showBalance() {
        System.out.println("💳 Current Balance: " + balance);
    }
}

// Main Class
public class BalanceAcc {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        BankAccount acc = new BankAccount();

        System.out.println("Enter the amount: ");
        double amount = sc.nextDouble();

        System.out.println("👉 Press 'd' to Deposit or 'w' to Withdraw: ");
        char choice = sc.next().charAt(0);

        if (choice == 'd' || choice == 'D') {
            acc.deposit(amount);
        } else if (choice == 'w' || choice == 'W') {
            acc.withdraw(amount);
        } else {
            System.out.println("⚠️ Invalid choice!");
        }

        acc.showBalance();
        sc.close();
    }
}
