Algumas dependências para criar API Spring Boot:
Spring Web, MySQL Driver, Spring Data JPA, Lombok, Spring Boot DevTools.

 
```java
@RestController
@RequestMapping("/api/games")
public class GameController 

        @Autowired
	private GameRepository gameRepository;

@PostMapping
	public Game cadastrar(@RequestBody Game game) {
	return gameRepository.save(game);
	}

@GetMapping
        public List<Game> listaTodos() {
	return gameRepository.findAll();
        }

@GetMapping("/{id}") 
         public Optional<Game> findOne(@PathVariable Long id) {
         return gameRepository.findById(id);
}

@DeleteMapping("/{id}")
          public String delete (@PathVariable Long id) {
          gameRepository.deleteById(id);
          return "O Game com Id: " + id + " Foi deletado com sucesso";
}

@PutMapping("/{id}") 
          public Game updateGame(@RequestBody Game game, @PathVariable Long id) {
          Game gameSaved = gameRepository.findById(id).get();
          gameSaved.setNome(game.getNome());
          gameSaved.setAno(game.getAno());
          return gameRepository.save(gameSaved);
}
}
```


O metodo POST é um Http e é usado com mais frequência para **criar** novos recursos.



O método HTTP GET é usado para **ler** (ou recuperar) uma representação de um recurso.



O PUT é utilizado com mais frequência para recursos de **atualização**



DELETE é usado para **excluir** um recurso identificado.

**********

## Relacionamento entre classes e tabelas. Usando JAVA, JPA, SPRING.
* Função @OneToMany. Ela irá relacionar **cidades** com minha outra classe **editora**, trazendo **uma ou mais** **editoras**
```java
	@JsonIgnoreProperties({ "cidades" })
	@OneToMany(cascade = CascadeType.ALL, mappedBy = "cidades")
	private List<Editora> editora = new ArrayList<>();
```
* Função @ManyToOne. Ela irá relacionar **editora** com minha outra classe cidades, trazendo apenas **uma** **cidade**
```java
@JsonIgnoreProperties({ "editora" })
	@ManyToOne
	private Cidades cidades;
```
* Agora está classe **livro** irá relacionar com minha classe editora, que relaciona com minha classe cidades

```java
	@ManyToOne
	private Editora editora; 
```
