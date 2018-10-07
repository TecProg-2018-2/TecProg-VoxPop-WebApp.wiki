## Exemplo de Asservitas

```ts
if ( isNaN(Number(this.offset)) && isNaN(Number(this.pages)) ) {
  this.handlePropositionsResponse(this.offset);
} else {
  this.assert(!isNaN(Number(this.offset)) || !isNaN(Number(this.pages)), 'Página não encontrada');
}
```