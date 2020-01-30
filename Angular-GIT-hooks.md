# Collection of our GIT hooks

**Important**: make sure you have all set up for the [Prettier](https://github.com/flowup/knowledge/wiki/Prettier) already in your project 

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
`npm i --save-dev husky @commitlint/cli @commitlint/config-conventional`

Finally, add a `commitlint.config.js` file to project root with the following content:
```
module.exports = {
  extends: ['@commitlint/config-conventional'],
};
```

