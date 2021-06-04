```
var times = ['Sao paulo', 'Palmeiras', 'Flamengo'];
```
* For
```
for (var i = 0; i < times.length; i++) {
   console.log(times[i]);
}
```
* forEach
```
times.forEach(function(nome) {
    console.log(nome);
})
```
* Map
```
times.map(function(nome) {
    console.log(nome);
})
```
* A princípio, da pra assumir que se o resultado é igual, eles fazem a mesma coisa. Mas fica claro se olharmos um pouco o forEach e o map n temos que nos preocupar com uma variável de índice.

## Entendendo ForEach
```
const retornoForEach = times.forEach((timeAtual) => {
    console.log(timeAtual);

    return timeAtual.toUpperCase();
})
console.log(retornoForEach)

// Sao paulo
// Palmeiras
// Flamengo
// undefined
```
## Entendendo Map
```
const retornoMap = times.map((timeAtual) => {
    console.log(timeAtual);

    return timeAtual.toUpperCase();
})
console.log(retornoMap)

// Sao paulo
// Palmeiras
// Flamengo
// [ 'SAO PAULO', 'PALMEIRAS', 'FLAMENGO' ]