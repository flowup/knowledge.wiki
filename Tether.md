## 🐞 Tether positioning is wrong (on wrong place) but corrects on resize.

This can be caused by `*ngIf` or any hiding function.

Call repositioning function when showing the tether.

```ts
this.menuTether.position();
```