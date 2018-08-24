* [Indentação](#indentação)
* [Comentários](#comentários)
* [Variáveis e Funções](#variável-e-função)
* [Classe](#class)
* [Interface](#interface)
* [Namespace](#namespace)
* [Enum](#enum)
* [`null` vs. `undefined`](#null-vs-undefined)
* [Tabs vs. Spaces](#spaces)
* [Array](#array)
* [Parenteses](#parenteses)
* [Chaves](#chaves)
* [Operações](#operações-matemáticas)


## Variável e Função
* Use `camelCase` para nome de funçoẽs e variáveis.

**Não recomendado**
```ts
var FooVar;
function BarFunc() { }
```
**Recomendado**
```ts
var fooVar;
function barFunc() { }
```

* Use uma única declaração para cada variável quando inicializar a mesma. 

**Não recomendado**
```ts
var x = 1; var y = 2
```
**Recomendado**
```ts
var x = 1, y = 2;
```
## Comentários
* Os comentários em blocos: `Classes` e `Métodos`, devem ser feitos da seguinte forma:

**Recomendado**
```ts
/**
  *  Comentários
  *  aqui dentro.
  */
```

**Não recomendado**
```ts
  //  Comentários
  //  aqui dentro.
```

* Os comentários simples, devem ser feitos da seguinte forma:

**Recomendado**
```ts
/* Comentário aqui dentro. */
```

**Não recomendado**
```ts
  //  Comentário aqui dentro.
```

## Classe
* Use `PascalCase` para nome de classes.

**Não recomendado**
```ts
class foo { }
```
**Recomendado**
```ts
class Foo { }
```
* Use `camelCase` para 'class member' e métodos.

**Não recomendado**
```ts
class Foo {
    Bar: number;
    Baz() { }
}
```
**Recomendado**
```ts
class Foo {
    bar: number;
    baz() { }
}
```
## Interface

* Use `PascalCase` para nomes.


* **Não** use `I` no começo do nome.


**Não recomendado**
```ts
interface IFoo {
}
```
**Recomendado**
```ts
interface Foo {
}
```

## Namespace

* Use `PascalCase` para nomes.

**Não recomendado**
```ts
namespace foo {
}
```
**Recomendado**
```ts
namespace Foo {
}
```

## Enum

* Use `PascalCase` para nomes em enums.

**Não recomendado**
```ts
enum color {
}
```
**Recomendado**
```ts
enum Color {
}
```

* Use `PascalCase` para enum member

**Não recomendado**
```ts
enum Color {
    red
}
```
**Recomendado**
```ts
enum Color {
    Red
}
```

## Null vs. Undefined

* De preferência não use nenhum dos dois.

**Não recomendado**
```ts
let foo = {x:123,y:undefined};
```
**Recomendado**
```ts
let foo:{x:number,y?:number} = {x:123};
```

* Use checagem *truthy* para **objetos** que possam ser `null` or `undefined`

**Não recomendado**
```ts
if (error === null)
```
**Recomendado**
```ts
if (error)
```

* Use `== undefined` / `!= undefined` (e não `===` / `!==`) para checar estados `null` / `undefined`. Nunca use outros valores para verificar (exemplo: `''`,`0`,`false`) e.g.

**Não recomendado**
```ts
if (error !== null)
```
**Recomendado**
```ts
if (error != undefined)
```

## Array

* Para arrays faça `foos:Foo[]` em vez de `foos:Array<Foo>`.

## Parenteses

* Não deixe espaços na parte de dentro do parenteses.

**Não recomendado**
```ts
if ( x < 10 ) 
```
**Recomendado**
```ts
if (x < 10) 
```

## Chaves

* Após o uso das estruturas condicionais e metodos, deve se aplicar espaço antes de abrir chaves(ex: {}).
* A primeira chave deve permanecer na mesma linha do operador.
* 'else' deve estar entre chaves, e com espaço separando.

**Não recomendado**
```ts
if(variavel = 0)
{  
   // código
}
else
{
   // código 
}
```
**Recomendado**
```ts
if(variavel = 0) {  
   // código
} else {
   // código 
}
```

## Operações Matemáticas

* Deve-se colocar espaço entre operadores.

**Não recomendado**
```ts
variavel=(1+2)*3;
```
**Recomendado**
```ts
variavel = (1 + 2) * 3;
```