import java.util.Scanner;

public class exercicio4{
    public static void main(String[] args)
{
    Scanner scanner = new
Scanner(System.in);

       System.out.print("digite seu nome: ");
       String nome = scanner.nextLine();

       System.out.println("bom dia, " + nome +"!" );

       scanner.close();
}
}
