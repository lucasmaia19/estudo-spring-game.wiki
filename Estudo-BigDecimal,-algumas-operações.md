* Utilizando o objeto double a subtração nos retornara: "0.010000000000000002". 
* Utilizando o objeto BigDecimal a subtração nos retornara um valor com mais precisão: "0.01".

```java

import java.math.BigDecimal;

public class BigDecimalTest {

	public static void main(String[] args) {

		double a = 0.03;
		double b = 0.04;
		double c = b - a;

		System.out.println(c);

		System.out.println("--------------");

		BigDecimal _a = new BigDecimal("0.03");
		BigDecimal _b = new BigDecimal("0.04");
		BigDecimal _c = _b.subtract(_a);
		System.out.println(_c);

    }

}

```

* Fazendo algumas operações com BigDecimal.
```java
import java.math.BigDecimal;

public class BigDecimalTest {

	public static void main(String[] args) {

                BigDecimal bd1 = new BigDecimal("4");
		BigDecimal bd2 = new BigDecimal("2");
		BigDecimal div2 = new BigDecimal("2");

		System.out.println(bd1.add(bd2));

		System.out.println(bd1.multiply(bd2));

		System.out.println(bd1.divide(div2));
		
		System.out.println(bd2.divide(div2));
		
		System.out.println(bd1.subtract(bd2));
     }

}
```
* Comparando números se é maior ou menor em relação ao outro.
```java
import java.math.BigDecimal;

public class BigDecimalTest {

	public static void main(String[] args) {

		BigDecimal bd1 = new BigDecimal("4");
		BigDecimal bd2 = new BigDecimal("2");


                if (bd1.compareTo(bd2) > 0) {
			System.out.println(bd1 + " é maior que " + bd2);
		}
                else if (bd1.compareTo(bd2) < 0) {
			System.out.println(bd2 + " é maior que " + bd1);
		}
                 else if (bd1.compareTo(bd2) == 0) {
			System.out.println(bd1 + " é igual a " + bd2);
		}

	}

}
```