## 1.

To add prettier install this Angular schematic locally without adding it to the dependencies (package.json)

`npm install @schuchard/prettier`

## 2.

Then run in an Angular CLI project's root directory:

`ng g @schuchard/prettier:add`

It will ask you some questions and you can hit enter (choose default) every time, config will be changed to our custom instead of default.

## 3.

**Add our [custom config](https://github.com/flowup/knowledge/blob/master/prettier.config.js)**

## 4.

Don't forget to add all generated files/folders to `.prettierignore` file

## 5.

In `package.json` scripts you need to enable linting **SCSS** instead of **CSS**.

Your script should look like this `"prettier --write \"**/*.{js,json,scss,md,ts,html}\""`

If you are using **Stylelint** do not forget forget have latest version of [config](https://github.com/flowup/knowledge/blob/master/.stylelintrc.json)
