# Creating new Angular project (or sandbox)
 - **Important**: Please do not skip steps when creating a new Angular project

## Generate project
 - When creating new project always use the Angular CLI tool (`ng`)
   - if already installed verify that it is in version **^1.0.0** with `ng -v`, reinstall it if at old version [guide here](https://github.com/angular/angular-cli#updating-angular-cli)
 - generate new project with `ng new {{customer-project}} --style=scss --prefix={{prefix}}`
    - `{{customer-project}}` is pair of customer name and project name, for example: `kvasar-permweb`, `kiwi-kapla` or `flowup-web`
      - sometimes there needs to be added a frontend suffix like `customer-project-fe`
    - `--style=scss` will set default style to SCSS
    - `{{prefix}}` will represent application prefix, in most of the existing projects we have the default `app` prefix, however, the best prefix is something that will identify projects components *(name of the project or customer, alternatively combination of customer and project initials)*

## First steps after generating new project
 - run `npm install @angular/language-service --save-dev` to activate Angular language service support in WebStorm (or other supported IDE)
 - copypaste these additional useful files to the project's root

### wercker.yml

```yml
box: flowup/wercker-nodejs-karma

build:
  steps:
    - script:
      name: install yarn
      code: npm install -g yarn@latest
    - script:
      name: report yarn version
      code: yarn --version
    - script:
      name: set yarn cache
      code: export YARN_CACHE=$WERCKER_CACHE_DIR/yarn
    - script:
      name: install dependencies
      code: HOME=$YARN_CACHE yarn
    - script:
      name: check code quality
      code: yarn lint
    - script:
      name: build
      code: yarn build:dev

deploy-s3:
  steps:
    - script:
      name: Correct name of the base tag for due to S3 limitations
      code: |
        sed -i -e "s@href=\"\/\"@href=\"/$WERCKER_GIT_REPOSITORY/$WERCKER_GIT_BRANCH/\"@g" ./dist/index.html
    - s3sync:
      key-id: $AWS_KEY
      key-secret: $AWS_SECRET
      bucket-url: s3://flowup/$WERCKER_GIT_REPOSITORY/$WERCKER_GIT_BRANCH/
```
### tslint.json

```json
{
  "rulesDirectory": [
    "node_modules/codelyzer"
  ],
  "rules": {
    "align": [
      true,
      "arguments",
      "parameters",
      "statements"
    ],
    "array-type": [
      true,
      "array"
    ],
    "arrow-return-shorthand": [
      true,
      "multiline"
    ],
    "ban-types": [
      true,
      [
        "Object",
        "Please use `{}` instead."
      ],
      [
        "String",
        "Please use `string` instead"
      ]
    ],
    "callable-types": true,
    "class-name": true,
    "comment-format": [
      true,
      "check-space"
    ],
    "component-class-suffix": true,
    "component-selector": [
      true,
      "element",
      "fu",
      "kebab-case"
    ],
    "curly": true,
    "directive-class-suffix": true,
    "directive-selector": [
      true,
      "attribute",
      "fu",
      "camelCase"
    ],
    "eofline": true,
    "forin": true,
    "import-blacklist": [true, "rxjs"],
    "import-spacing": true,
    "indent": [
      true,
      "spaces"
    ],
    "interface-over-type-literal": true,
    "invoke-injectable": true,
    "label-position": true,
    "linebreak-style": [
      true,
      "LF"
    ],
    "max-classes-per-file": [
      true,
      1
    ],
    "max-line-length": [
      true,
      140
    ],
    "member-access": false,
    "member-ordering": [
      true,
      "static-before-instance",
      "variables-before-functions"
    ],
    "no-access-missing-member": true,
    "no-arg": true,
    "no-bitwise": true,
    "no-conditional-assignment": true,
    "no-console": [
      true,
      "debug",
      "log",
      "time",
      "timeEnd",
      "trace"
    ],
    "no-construct": true,
    "no-debugger": true,
    "no-default-export": true,
    "no-duplicate-variable": true,
    "no-empty": true,
    "no-empty-interface": true,
    "no-eval": true,
    "no-inferrable-types": [true, "ignore-params"],
    "no-input-rename": true,
    "no-invalid-this": true,
    "no-misused-new": true,
    "no-output-rename": true,
    "no-shadowed-variable": true,
    "no-string-literal": false,
    "no-string-throw": true,
    "no-switch-case-fall-through": true,
    "no-trailing-whitespace": true,
    "no-unnecessary-initializer": true,
    "no-unsafe-finally": true,
    "no-unused-expression": true,
    "no-unused-variable": true,
    "no-use-before-declare": true,
    "no-var-keyword": true,
    "object-literal-sort-keys": false,
    "one-line": [
      true,
      "check-open-brace",
      "check-catch",
      "check-else",
      "check-whitespace"
    ],
    "prefer-const": true,
    "prefer-for-of": true,
    "prefer-method-signature": true,
    "quotemark": [
      true,
      "single"
    ],
    "radix": true,
    "semicolon": [
      true,
      "always",
      "ignore-bound-class-methods"
    ],
    "space-before-function-paren": [
      true,
      {
        "anonymous": "always",
        "named": "never",
        "asyncArrow": "always"
      }
    ],
    "templates-use-public": true,
    "triple-equals": [
      true,
      "allow-null-check",
      "allow-undefined-check"
    ],
    "typedef": [
      true,
      "call-signature",
      "parameter"
    ],
    "typedef-whitespace": [
      true,
      {
        "call-signature": "nospace",
        "index-signature": "nospace",
        "parameter": "nospace",
        "property-declaration": "nospace",
        "variable-declaration": "nospace"
      }
    ],
    "typeof-compare": true,
    "unified-signatures": true,
    "use-host-property-decorator": true,
    "use-input-property-decorator": true,
    "use-isnan": true,
    "use-life-cycle-interface": true,
    "use-output-property-decorator": true,
    "use-pipe-transform-interface": true,
    "variable-name": [true, "ban-keywords", "check-format"],
    "whitespace": [
      true,
      "check-branch",
      "check-decl",
      "check-operator",
      "check-separator",
      "check-type"
    ]
  }
}
```
**NOTE** after adding this TSLint, you might need to resolve some errors in generated files, these are some of them:
 - methods return types in `app.po.ts`
```typescript
import { browser, by, element } from 'protractor';
import { promise as wdpromise } from 'selenium-webdriver';

export class /* CLI generated class name */ {
  navigateTo(): wdpromise.Promise<any> {
    return browser.get('/');
  }

  getParagraphText(): Promise<string> {
    return element(by.css(/* css selector (for example 'app-root h1') */)).getText();
  }
}
```

 - karma loaded function in `test.ts`

```typescript
// Prevent Karma from running prematurely.
__karma__.loaded = function(): any {
  /* useless but needed comment */
};
```

 - add compiler option to `tsconfig.json` in project's root
```json
  "compilerOptions": {
      ...
    "noImplicitAny": true,
      ...
  }
```

## Orchestration

## Project Structure

