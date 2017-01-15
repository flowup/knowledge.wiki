## Creating new Angular project (or sandbox)

### wercker.yml

```yml
box: flowup/wercker-nodejs-karma

build:
  steps:
    - script:
      name: install yarn
      code: npm install -g yarn@0.17.9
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

