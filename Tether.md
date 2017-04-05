## 🐞 Tether positioning is wrong (on wrong place) but corrects on resize.

This can be caused by `*ngIf` or any hiding function.

Call repositioning function when showing the tether.

```ts
this.menuTether.position();
```

If this doesn't work for whatever reason, try to call it from ngAfterViewChecked() function.