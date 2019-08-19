# GIT hooks with NodeJS

To set up automatic GIT hooks triggered by commits, pushes, etc. (which can be effectively managed and enforced upstream) run `npm install husky @commitlint/cli @commitlint/config-conventional --save-dev` and add the following to `package.json`:

```typescript
{
  // ...
  "husky": {
    "pre-commit": "npm run lint",  // e.g.
    "commit-msg": "commitlint -E HUSKY_GIT_PARAMS",
    "pre-push": "npm run lint && npm test"  // e.g.
  }
  // ...
}
```

Finally, add a `commitlint.config.js` file to project root with the following content:

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
};
```
