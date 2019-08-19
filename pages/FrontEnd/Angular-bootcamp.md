# 1. část

# 2. část
Slidy: [Google Slides](https://docs.google.com/presentation/d/1pqz6K7_3GC27WnpF1IlzKIA6dsQa7QGein4kTlvadnE)

Zdroje:
* [message.component.html](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/02-typescript-components/message.component.html)
* [message.component.css](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/02-typescript-components/message.component.css)
* [app.component.html](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/02-typescript-components/app.component.html)
* [app.component.css](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/02-typescript-components/app.component.css)
* [styles.css](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/02-typescript-components/styles.css)
* úprava `index.html`:

```html
<html lang="en">
  <head>
    ...
    <link
      href="https://fonts.googleapis.com/css?family=Roboto&display=swap"
      rel="stylesheet"
    />
  </head>
  ...
</html>
```

# 3. část

Zdroje:
* [message-list.component.html](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/03-state-management/message-list.component.html)
* [message-list.component.css](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/03-state-management/message-list.component.css)
* [message.model.ts](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/03-state-management/message.model.ts)
* [author.model.ts](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/03-state-management/author.model.ts)
* [utils.ts](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/03-state-management/utils.ts)

# 4. část

# 5. část

Zdroje:
* [message-form.component.html](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/05-forms/message-form.component.html)
* [message-form.component.css](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/05-forms/message-form.component.css)

# 6. část

```ts
const replacements = [
  { pattern: /:-?\)/g, emoji: '\uD83D\uDE42' },
  { pattern: /:-?D/g, emoji: '\uD83D\uDE04' },
  { pattern: /;-?\)/g, emoji: '\uD83D\uDE09' },
  { pattern: /XD/g, emoji: '\uD83D\uDE06' },
  { pattern: /:-?\*/g, emoji: '\uD83D\uDE18' },
  { pattern: /\^\^/g, emoji: '\uD83D\uDE0A' },
  { pattern: /:-?P/g, emoji: '\uD83D\uDE1B' },
  { pattern: /;-?P/g, emoji: '\uD83D\uDE1C' },
  { pattern: /:-?\|/g, emoji: '\uD83D\uDE10' },
  { pattern: /8-?\)/g, emoji: '\uD83D\uDE0E' },
  { pattern: /:-?\(/g, emoji: '\uD83D\uDE1E' },
  { pattern: /:-?[oO]/g, emoji: '\uD83D\uDE2E' },
  { pattern: /:'-?\(/g, emoji: '\uD83D\uDE22' },
  { pattern: /></g, emoji: '\uD83D\uDE16' },
  { pattern: /\+1/g, emoji: '\uD83D\uDC4D' },
  { pattern: /-1/g, emoji: '\uD83D\uDC4E' },
  { pattern: /<3/g, emoji: '\uD83D\uDC93' },
];
```

# 7. část

Zdroje:
* [like.model.ts](https://github.com/flowup/knowledge/blob/ng-bootcamp/ng-bootcamp/07-advanced-rxjs/like.model.ts)
* úprava `index.html`:
```html
<html lang="en">
  <head>
    ...
    <link
      href="https://fonts.googleapis.com/icon?family=Material+Icons"
      rel="stylesheet"
    />
  </head>
  ...
</html>
```
* úprava `message.component.html`:
```html
<div class="message">
  ...
  <div class="text-wrapper">
    <div class="text">{{ message.text | emoji }}</div>
    <div class="likes">
      <i class="material-icons like-icon">thumb_up</i>
      <span class="likes-count">LIKES</span>
    </div>
  </div>
</div>
```

# 8. část

Zdroje:
* úprava `message.component.css`:
```css
@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

.message {
  padding: 20px 25px;
  animation: fade-in 1s ease-in;
}

...
```