# Creating new Angular project
 - **Important**: Please do not skip steps when creating a new Angular project

## Generate project
 - When creating new project always use the Angular CLI tool (`ng`)
   - if already installed **verify** that it is in version **^6.0.0** with `ng -v`
 - generate new project with 
   `ng new {{customer-project}} --style=scss --prefix={{prefix}} --routing=true --service-worker`
    - `{{customer-project}}` is pair of customer name and project name, for example: `kvasar-permweb`, `kiwi-kapla` or `flowup-web`
      - sometimes there needs to be added a frontend suffix like `customer-project-fe`
    - `--style=scss` will set default style to SCSS
    - `--service-worker` should be included so application will be generated as base for a PWA with service workers
    - `{{prefix}}` will represent application prefix, in most of the existing projects we have the default `app` prefix, however, the best prefix is something that will identify projects components *(name of the project or customer, alternatively combination of customer and project initials)*

## First steps after generating new project
 - run `npm install @angular/language-service --save-dev` or `yarn add @angular/language-service` to activate Angular language service support in WebStorm (or other supported IDE)
 - copypaste these additional useful files to the project's root

### Angular CLI configuration

add the following to .angular-cli.json's `architect.build.options` property:
```json
      "stylePreprocessorOptions": {
        "includePaths": [
          "src"
        ]
      },
```

- thanks to include paths `"."` you should be able to import scss files with relative path names
```scss
@import 'variables'; // style located at src/
@import '~@angular/material/prebuilt-themes/indigo-pink.css'; // style from node_modules
``` 

### Defualut style reset

put this style to your `style.scss` in `src`

```css
/** WARNING: Do NOT import this file in any component style */

html, body {
  height: 100%;
}

body {
  line-height: 1;
}

* {
  margin: 0;
  padding: 0;
  outline: none;
  box-sizing: border-box;
}

input {  /* stylelint-disable-line selector-no-type */
  border: none;
  background: none;
}
```

### TS lint

put [tslint.json](https://github.com/flowup/knowledge/blob/master/tslint.json) into the project root

**note** do not forget to change the component prefix rule to match the project `{{prefix}}`

**note** do not forget that after adding this TS Lint, you might need to resolve some errors in generated files, these are some of them:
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
declare const __karma__: any;

// Prevent Karma from running prematurely.
__karma__.loaded = function(): any {
  /* useless but needed comment */
};
```

 - add compiler option to `tsconfig.json` in project's root
```json
  "compilerOptions": {
      ...
    "forceConsistentCasingInFileNames": true,
    "newLine": "LF",
    "noImplicitAny": true,
    "noImplicitReturns": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "strictNullChecks": true,
      ...
  }
```

### TS Lint immutable
- run `npm install tslint-immutable --save-dev` or `yarn add tslint-immutable` to install tslint-immutable

### Style lint

put [.stylelintrc.json](https://github.com/flowup/knowledge/blob/master/.stylelintrc.json) into the project root
for "stylelint": "^8.2.0"

run `npm install stylelint --save-dev`
add this line in `package.json`
```typescript
scripts: {
...
"stylelint": "stylelint 'src/**/*.scss'",
...
}
``` 

## Additional schematics
Add this in `angular.json` to the root where the `version` and `projects` are
(you might want to remove the `"spec": false` if you want the spec files to be generated
```json
  "schematics": {
    "@schematics/angular:component": {
      "changeDetection": "OnPush",
      "spec": false
    },
    "@schematics/angular:directive": {
      "spec": false
    },
    "@schematics/angular:module": {
      "spec": false
    },
    "@schematics/angular:service": {
      "spec": false
    },
    "@schematics/angular:pipe": {
      "spec": false
    },
    "@schematics/angular:class": {
      "spec": false
    }
  },
```

# NGRX store, effect, tools
- if project will use NGRX for state management, continue with setup https://github.com/flowup/knowledge/wiki/NgRx 

