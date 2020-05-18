Comando para fazer deploy de uma API RESTful

* Iniciar 
```
git init
```
* Adicionar
```
git add .
```
* Mensagem
``` 
git commit -am "Commit"
```
* Iniciando os comandos do heroku/logar no heroku
```
heroku login
```
* Criar aplicação no heroku
``` 
heroku create aw-"nome da api"
exemplo: heroku create aw-games/api
```
* Vincular um banco de dados
```
heroku addons:create"nome do banco de dados"
exemplo: heroku addons:create heroku-postgresql:hobby-dev
```
* Enviar o código fonte
```
git push heroku master
```
* Abrir a aplicação
```
heroku open
```



 