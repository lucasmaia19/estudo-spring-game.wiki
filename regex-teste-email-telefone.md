Validar email e telefone, ou seja, informar que email / telefone é e
analisar por meio do padrão regex se é verdadeiro ou falso

´´´
public class TestScanner {
	public static void main(String[] args) {

        String regex = "[expressões regulares]";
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

´´´