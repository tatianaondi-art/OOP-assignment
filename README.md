[BankingMain.java](https://github.com/user-attachments/files/36208284/BankingMain.java)
[BankAccount.java](https://github.com/user-attachments/files/36208280/BankAccount.java)
# OOP-assignment
Creating an object
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        GitHubRepo repo1 = new GitHubRepo();
        repo1.getRepoInfo(repo1);
        // repo1.getRepoInfo();

        Scanner scanner = new Scanner(System.in);
        String name = scanner.nextLine();

        System.out.println("Repository name: " + name);
        scanner.close();
    }
}


*BankAccount.java
public class BankAccount {
    private String accountNumber;
    private String accountHolder;
    private double balance;

    public BankAccount(String accountNumber, String accountHolder, double initialBalance) {
        setAccountNumber(accountNumber);
        setAccountHolder(accountHolder);
        if (initialBalance >= 0) {
            this.balance = initialBalance;
        } else {
            System.out.println("Initial balance cannot be negative. Setting balance to 0.0.");
            this.balance = 0.0;
        }
    }

    public String getAccountNumber() {
        return accountNumber;
    }

    public void setAccountNumber(String accountNumber) {
        if (accountNumber != null && !accountNumber.trim().isEmpty()) {
            this.accountNumber = accountNumber;
        } else {
            System.out.println("Invalid account number.");
        }
    }

    public String getAccountHolder() {
        return accountHolder;
    }

    public void setAccountHolder(String accountHolder) {
        if (accountHolder != null && !accountHolder.trim().isEmpty()) {
            this.accountHolder = accountHolder;
        } else {
            System.out.println("Account holder name cannot be empty.");
        }
    }

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited " + amount + " into " + accountNumber + ". New balance: " + balance);
        } else {
            System.out.println("Deposit amount must be greater than zero.");
        }
    }

    public void withdraw(double amount) {
        if (amount <= 0) {
            System.out.println("Withdrawal amount must be greater than zero.");
        } else if (amount > balance) {
            System.out.println("Insufficient funds in account " + accountNumber + ".");
        } else {
            balance -= amount;
            System.out.println("Withdrew " + amount + " from " + accountNumber + ". New balance: " + balance);
        }
    }

    public void displayAccountInfo() {
        System.out.println("Account: " + accountNumber + " | Holder: " + accountHolder + " | Balance: " + balance);
    }
}


*BankingMain.java
public class BankingMain {
    
    public static void main(String[] args) {
        // Create and test at least two BankAccount objects
        BankAccount account1 = new BankAccount("ACC1001", "Amina Kamau", 500.0);
        BankAccount account2 = new BankAccount("ACC1002", "Brian Otieno", 1200.0);

        account1.displayAccountInfo();
        account2.displayAccountInfo();

        // Test valid operations
        account1.deposit(250.0);
        account1.withdraw(150.0);

        account2.withdraw(300.0);
        account2.deposit(100.0);

        // Test validation / invalid operations
        account1.deposit(-50.0);
        account1.withdraw(5000.0);
        account2.setAccountHolder("");

        System.out.println("\nFinal Account States:");
        account1.displayAccountInfo();
        account2.displayAccountInfo();
    }

}
