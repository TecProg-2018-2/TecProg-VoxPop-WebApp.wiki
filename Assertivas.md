## Exemplo de Assertivas

```ts
assert = require('assert');
this.assert.ok(request.contactReason != '' && request.email != '' &&
                  request.text != '' && request.topic != '');
```

```ts
if ( isNaN(Number(this.offset)) && isNaN(Number(this.pages)) ) {
  this.handlePropositionsResponse(this.offset);
} else {
  this.assert(!isNaN(Number(this.offset)) || !isNaN(Number(this.pages)), 'Página não encontrada');
}
```

