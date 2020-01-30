# Collection of our GIT hooks

Add this to your `package.json`
```
  "husky": {
    "hooks": {
      "pre-commit": "pretty-quick --staged",
      "commit-msg": "commitlint -E HUSKY_GIT_PARAMS",
      "pre-push": "npm run lint && npm run test"
    }
  }
```

Install all needed packages
`npm i --save-dev husky pretty-quick @commitlint/cli @commitlint/config-conventional`

If you are using the `commitlint` do not forget to add `commitlint.config.js` file
```
module.exports = {
  extends: ['@commitlint/config-conventional'],
};
```