
***
LocalDate é um objeto de data e hora imutável que representa uma data, geralmente vista como ano-mês-dia.

```
import java.time.LocalDate;

public class Comparação {

	public static void main(String[] args) {

		LocalDate data = LocalDate.of(primeira data para comparação);

		LocalDate hoje = LocalDate.of(segunda data para comparação);

		if (data.compareTo(hoje) > 0) {
			System.out.println(data + " É maior que " + hoje);

		} else if (data.compareTo(hoje) < 0) {
			System.out.println(data + " É menor que " + hoje);
		}
		
		else if (hoje.compareTo(data) == 0) {
			System.out.println(data + " É igual a: " + hoje);
		}

	}

}

```


***

***

***

***
