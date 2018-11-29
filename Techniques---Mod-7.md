# Examples

## Example 1 -  Decomposition in atomic functions (T36)

Before
```ts
  setSidebar(sidebarCookie: any) {
    // If sidebar cookie inexists, the sidebar is deactivate
    if (sidebarCookie === 'true') {
      const sidebarStatus: HTMLElement = document.getElementById('sidebar');
      this.assert.ifError(sidebarStatus == null);
      sidebarStatus.classList.toggle('active');
      const contentStatus: HTMLElement = document.getElementById('content');
      contentStatus.classList.toggle('active');
    } else {
       const sidebarStatus: HTMLElement = document.getElementById('sidebar');
       this.assert.ifError(sidebarStatus == null);
       sidebarStatus.classList.toggle('deactive');
       const contentStatus: HTMLElement = document.getElementById('content');
       contentStatus.classList.toggle('deactive');
    }
  }
```

After
```ts
  setSidebar(sidebarCookie: any) {
    // If sidebar cookie inexists, the sidebar is deactivate
    if (sidebarCookie === 'true') {
      this.showStyleSuccess();
    } else {
      this.showStyleFailed();
    }
  }

  showStyleSuccess() {
    const sidebarStatus: HTMLElement = document.getElementById('sidebar');
      this.assert.ifError(sidebarStatus == null);
      sidebarStatus.classList.toggle('active');
    const contentStatus: HTMLElement = document.getElementById('content');
      contentStatus.classList.toggle('active');
  }

  showStyleFailed() {
    const sidebarStatus: HTMLElement = document.getElementById('sidebar');
      this.assert.ifError(sidebarStatus == null);
      sidebarStatus.classList.toggle('deactive');
    const contentStatus: HTMLElement = document.getElementById('content');
      contentStatus.classList.toggle('deactive');
  }
```

Test
```ts
it('Should show options when toggle option is clicked', fakeAsync(() => {
    fixture.detectChanges();
    const toggleButton = fixture.debugElement.nativeElement(By.css('[sidebar]'));
    toggleButton[0].nativeElement.click();
    tick();
    fixture.detectChanges();
    const list = fixture.debugElement.nativeElement(By.css('active'));
    console.log(list[0]);
}));
```

## Example 2 -  Function paragraphs (T34 e T35)

```ts
  // Paragraph for styles of sidebar
  showStyleSuccess() {
    const sidebarStatus: HTMLElement = document.getElementById('sidebar');
      this.assert.ifError(sidebarStatus == null);
      sidebarStatus.classList.toggle('active');
    const contentStatus: HTMLElement = document.getElementById('content');
      contentStatus.classList.toggle('active');
  }

  showStyleFailed() {
    const sidebarStatus: HTMLElement = document.getElementById('sidebar');
      this.assert.ifError(sidebarStatus == null);
      sidebarStatus.classList.toggle('deactive');
    const contentStatus: HTMLElement = document.getElementById('content');
      contentStatus.classList.toggle('deactive');
  }

   getStyle() {
      let styleStatus;
      /*
      * If token is empty, the status of sidebar is 'disabled'
      * Else sidebar is active
      */
      if (this.token.getToken() === '') {
        styleStatus = 'disabled';
      } else {
        styleStatus = '';
      }
        return styleStatus;
    }
```