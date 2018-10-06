## Assert Component

```ts
export class AssertComponent {
    assert(condition, message) {
        if (!condition) {
            message = message || 'Assertion failed';
            if (typeof Error !== 'undefined') {
                console.log('ERRO!');
                throw new Error(message);
            }
            throw message; // Fallback
        }
    }
}
```

## Exemplo de Asservitas
```ts
this.assert.assert(user.username!=null, 'Usuário vazio');
```

```ts
if ( isNaN(Number(this.offset)) && isNaN(Number(this.pages)) ) {
        this.handlePropositionsResponse(this.offset);
      } else {
        this.assertComponent.assert(!isNaN(Number(this.offset)) || !isNaN(Number(this.pages)), 'Página não encontrada');
      }
}
```