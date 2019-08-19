## Safari transparent bug

Never use css keyword `transparent` in gradients, it is [bugged on Safari](https://stackoverflow.com/questions/11829410/css3-gradient-rendering-issues-from-transparent-to-white). Instead use `rgba(255, 255, 255, 0)`.

## Using custom icon fonts

1. Use [Icomoon](https://icomoon.io/app/)
2. You can upload icons (preferably SVGs, but it can be other whole font)
3. Select icons you need
4. Click generate font
5. Everything is in downloaded folder (fonts for all browsers including IE, CSS, example HTML page)
6. Copy fonts to your project
7. Copy CSS to your project (if used in whole then put into style.scss, otherwise to component scss)
8. Profit

## CSS references

[Awesome CSS](https://github.com/sotayamashita/awesome-css)
[CSS large scale developing](https://medium.com/@fat/mediums-css-is-actually-pretty-fucking-good-b8e2a6c78b06#.nw0z7fxga)
[CSS best practice guide](https://github.com/grvcoelho/css)

## CSS cheat sheets

![css_cheatsheet](https://i2.wp.com/codingsec.net/wp-content/uploads/2016/04/css-cheat-sheet-0-e1459874948392.png)
![css_cheatsheet2](https://i0.wp.com/codingsec.net/wp-content/uploads/2016/04/css-cheat-sheet-1.png?w=2480&ssl=1)
