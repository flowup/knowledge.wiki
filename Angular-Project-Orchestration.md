# Creating new Angular project (or sandbox)

## Generate project
 - When creating new project always use the Angular CLI tool (`ng`)
   - if already installed verify that it is in version **^1.0.0** with `ng -v`, reinstall it if at old version [guide here](https://github.com/angular/angular-cli#updating-angular-cli)
 - generate new project with `ng new {{customer-project}} --style=scss --prefix={{prefix}}`
    - `{{customer-project}}` is pair of customer name and project name, for example: `kvasar-permweb`, `kiwi-kapla` or `flowup-web`
      - sometimes there needs to be added a frontend suffix like `customer-project-fe`
    - `--style=scss` will set default style to SCSS
    - `{{prefix}}` will represent application prefix, in most of the existing projects we have the default `app` prefix, however, the best prefix is something that will identify projects components *(name of the project or customer, alternatively combination of customer and project initials)*

## Additonal useful files for project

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

## Orchestration

## Project Structure

