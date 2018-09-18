## Freedom & Responsibility

## Ownership

> These are only notes, TODO: make it nice
- everything has an owner, from issue to product feature, to the whole product team/s
- owner of the whole product is a customer
- as the name of `owner` does not reflect his rights, we will call these people captains
- the captain has a sole responsibility for the chunk of work (issue, feature, service, etc.)

## Language

## Attendance

**On-site**

**Home Office**

## Communication

## Creating Issues

Issues are one of the tools of asynchronous communication across teams. They allow us to describe and let others know there are things to be solved, without explicitly asking (polling) everyone in the team what they are working on.

However, there are certain rules to follow. These rules help you create issues that can be fully understood by your team:

**Naming conventions**

Naming may be the most important part when searching for an issue or trying to determine what's going on in the project.

**Issue examples**:
- `user registration results in 500 when registering an existing user` (describe what's going on)
- `calling any endpoint results in a CORS error on staging` (don't forget to mention the environment when the project runs on multiple)

**How NOT to write issues - examples**:
- `CORS` (where? when? which endpoints are affected? is it feature request or bug?)
- `backend should return the correct model` (what model? which service? what endpoints? when?)

**Feature request examples**:
- `add support for Cloud Pub/Sub sink in notification service` (describe high-level of feature)
- `users should automatically redirect to dashboard after login` (use *should* when the feature is non-blocking but important)
- `products should be automatically backed up Zipped on a Cloud Bucket every 24h` (use self-descriptive text that helps to decide who should be responsible even by the title - in this case, products maintainer)
- `consider switching to the Go1.11 (avg. perf. boost 20%)` (use *consider* for non-blocking, nice to have features such as dependency update)
- `switch to Go1.11 to get rid of the Sort() security flaw` (this describes a need to switch for the security reasons - this issues should also be labeled accordingly)

**How not to write feature requests - examples**:
- `add statistics` (what statistics/metrics are to be used? Which service?)
- `redirect users to dashboard` (when should we redirect the users? Good issue can be found above)
- `research Istio` (always be specific. When creating such a big research it can't be named easily, split it into multiple issues)

**Using labels**

Each project should have blue labels `comp: <component>` which can be used to tell which component is affected. These components can reflect both, frontend and backend related tasks and it's up to the team to decide what they consider to be a component. Some examples:
- `comp: elasticsearch` (infrastructure related to the elasticsearch)
- `comp: auth` (code related to user authentication and authorization)
- `comp: dashboard` (code related to the dashboard)
- `comp: api` (high level component related to all API cals, e.g. CORS)
- `comp: product` (microservice-level component that affects the product microservice)

## Giving Feedback