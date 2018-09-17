## Infrastructure

## Solving Issues

## Escalation Policies

## Communicating Infrastructure Changes

Because Infrastructural changes can affect many teams outside of FlowUp, it's important to let others know we are doing changes. There is unfortunately no single point of contact that will broadcast the message. However, it's important to let Project Managers of all affected projects know beforehand, that any changes are to be done.

**Change Management Process**
- Start by [creating an issue](https://github.com/flowup/knowledge/wiki/Onboarding:-General-Information#creating-issues) within the infrastructure repository
- The issue should be discussed with all affected teams before any changes are made. This will prevent any unwanted changes and let others prepare for the change.
- Test the change on a production deployment - simply put the project up on a testing environment with the same configurations and test if it works as expected (TODO: link to expectations)
- Schedule the deployment at least 2 weeks away from the change announcement, so everybody has time to prepare
- Communicate any possible downtimes and reserve time of teams to take a look if the change didn't break something

## Postmortems

## Links to helpful repositories

- [Infrastructure repository for the main GCP project](https://github.com/flowup/knowledge)
- [Terraform modules used across all projects](https://github.com/flowup/terraform)