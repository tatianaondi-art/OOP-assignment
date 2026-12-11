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
