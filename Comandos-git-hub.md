
## Colocar projeto no GitHub
* Configurar o usuário e email
```
git config --global user.name "seu usuário"
git config --global user.email "seu email"
```
* Iniciar
```
git init
```
* Vincular repositório local com um repositório remoto
```
git remote add origin "link Clonar ou Baixar"
```
* Atualizar os arquivos
```
git pull origin master
```
* Eliminar repositorio
```
rm -rf .git
```
git remote remove origin
```
* Enviar arquivos
```
git add .
```
* Commitar codigo
```
git commit -m "texto"
```
* Enviar para nosso servidor
```
git push
```

## Atualizar o projeto no GitHub
* Para ver se tem atualizações
```
git status
```
* Para enviar o arquivo atualizado
```
git add .
```
* Para colocar nome no arquivo atualizado
```
git commit -m "nome do arquivo atualizado" 
```
* Para enviar o arquivo atualizado para o GitHub
```
git push
```