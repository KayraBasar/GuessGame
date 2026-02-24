import java.util.Scanner;
import java.util.Random;

public class GuessGame {
    private int numberToGuess;
    private int attempts;

    public GuessGame() {
        Random rand = new Random();
        numberToGuess = rand.nextInt(100) + 1; // 1-100 arası sayı
        attempts = 0;
    }

    public void play() {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Tahmin Oyunu Başladı! 1 ile 100 arasında bir sayı tuttum.");
        
        while (true) {
            System.out.print("Tahmininiz: ");
            int guess = scanner.nextInt();
            attempts++;

            if (guess == numberToGuess) {
                System.out.println("🎉 Tebrikler! " + attempts + " denemede bildiniz.");
                break;
            } else if (guess < numberToGuess) {
                System.out.println("Daha büyük bir sayı deneyin.");
            } else {
                System.out.println("Daha küçük bir sayı deneyin.");
            }
        }
        scanner.close();
    }

    public static void main(String[] args) {
        GuessGame game = new GuessGame();
        game.play();
    }
}
