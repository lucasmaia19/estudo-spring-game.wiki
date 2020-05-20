Validar email e telefone, ou seja, informar que email / telefone é e
analisar por meio do padrão regex se é verdadeiro ou falso


```java 
* Validação de email 

	public static void main(String[] args) {
		String regex = "^[_A-Za-z0-9-\\+]+(\\.[_A-Za-z0-9-]+)*@";
		
		Scanner scanner = new Scanner(System.in);
		System.out.println("Digite um email: ");
		String texto = scanner.next();

		Pattern pattern = Pattern.compile(regex);
		Matcher matcher = pattern.matcher(texto);


		if (matcher.find()) {
			System.out.println("email valido");
		} else {
			System.out.println("email invalido");
		}
		
		scanner.close();

```
Um **Pattern** define a expressão regular. Este **Pattern** permite criar um objeto **Matcher** para uma determinada sequência. Este Matcher permite executar operações de expressão regular na String.


* Validação de telefone

```java

import java.util.Scanner;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class RegexTest {
		
		public static void main(String[] args) {
			String regex = "\\d{10}";
			
			Scanner scanner = new Scanner(System.in);
			System.out.println("Digite um telefone com DDD: ");
			String texto = scanner.next();

			Pattern pattern = Pattern.compile(regex);
			Matcher matcher = pattern.matcher(texto);


			if (matcher.find()) {
				System.out.println("telefone valido");
			} else {
				System.out.println("telefone invalido");
			}
			
			scanner.close();

	}

}

```
