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

## Example 2 -  Decomposition in atomic functions (T36)

```ts

```