Validar email e telefone, ou seja, informar que email / telefone é e
analisar por meio do padrão regex se é verdadeiro ou falso


´´´
   

	public static void main(String[] args) {
		String regex = "[A-Za-z]";
		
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
O método **matches** especifica uma expressão regular e **localiza o conteúdo** do objeto String em que está sendo aplicada essa expressão. Para saber se essa correspondência foi atendida ou não, é retornado um valor booleano (true ou false).
