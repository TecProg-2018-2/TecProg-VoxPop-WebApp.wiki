# Examples

## Example 1 - Prioritize clarity (T22) e Default Behavior (T23)
Before
```ts
errorHandler(statusRequest: any) {
    if (statusRequest === 401) {
      document.getElementById('contactFail').style.display = 'block';
      return true;
    }
    if (statusRequest === 500) {
      document.getElementById('contactFail').style.display = 'block';
      return true;
    }
    if (statusRequest === 400) {
      document.getElementById('contactFail').style.display = 'block';
      return true;
    }
    return false;
  }
```

After
```ts
errorHandler(statusRequest: any) {
    if (statusRequest === 401 || statusRequest === 500 || statusRequest === 400) {
      document.getElementById('contactFail').style.display = 'block';
      return true;
    } else {
      return false;
    }
  }
```

## Example 2 - Prioritize clarity (T22) e Default Behavior (T23)
Before
```ts
if (this.requester.didSucceed(statusMsg)) {
        document.getElementById('contactSuccess').style.display = 'block';
      }
```

After
```ts
 if (this.requester.didSucceed(statusMsg)) {
        document.getElementById('contactSuccess').style.display = 'block';
      } else {
        document.getElementById('contactSuccess').style.display = 'none';
      }
```

## Example 3 - Use standard language constructs (T27)
Before
```ts
input = {
    topic: '',
    email: '',
    contactReason: '',
    text: ''
  };
```

After
```ts
 input: MessageModel;

export class MessageModel {
    constructor(
        public topic: string,
        public email: string,
        public contactReason: string,
        public text: string,
    ) { }
}
```

## Example 3 - Use standard language constructs (T27)
Before
```ts
parlimentarian: any = {
    name: '',
    gender: '',
    partido: '',
    federal_unit: '',
    photo: '',
    birth_date: '',
    education: '',
    email: '',
    compatibility: '',
  };
```

After
```ts
 parlimentarian: ParlimentarianCompModel;


export class ParlimentarianCompModel  {
    constructor(
        public id: number = 0,
        public name: string = '',
        public gender: string = '',
        public political_party: string = '',
        public federal_unit: string = '',
        public photo: string = '',
        public birth_date: string = '',
        public education: string = '',
        public email: string = '',
        public compatibility: string = '',
        ) {}
}
```