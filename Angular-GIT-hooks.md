# Collection of our GIT hooks

Add this to your `package.json`



```
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS",
      "pre-push": "npm run lint && npm run test"
    }
  },
  "lint-staged": {
    "*.{js,ts,json,yaml,css,scss,md,html,component.html}": [
      "prettier --write",
      "git add"
    ]
  }
```