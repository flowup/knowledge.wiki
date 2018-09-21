## Freedom & Responsibility

- TODO: dress code
- TODO: cultural values 
- TODO: issue responsibility (informed captains), solving problems instead of ignoring them
- TODO: knowledge sharing
- **TODO: cleanness in office**

## Ownership

> These are only notes, TODO: make it nice
- everything has an owner, from issue to product feature, to the whole product team/s
- owner of the whole product is a customer
- as the name of `owner` does not reflect his rights, we will call these people captains
- the captain has a sole responsibility for the chunk of work (issue, feature, service, etc.)

## Language

- TODO: contract language
- TODO: communication in the client's native language

Our official language is English - Github, internal guidelines, researches, presentations, code documentation. Everything that has a company name on it should be written in English. Everywhere else, feel free to use any language you want, _amigo_! :) 

## Attendance

- TODO: full-time attendance refactor

The amount of time to be spend at work depends on what kind of contract you have. Full-timers are expected to work 40 hours a week, but there is no strict working time, you are free to manage it on your own. Most of our colleagues come at 9 AM and leave at 5 PM. It is considered as our main working time, although you can always find someone in the office during the whole day.

Part-timers, usually students, are a little bit more flexible. They are allowed to manage their working time to fit the schedule and all school-related activities. Also, we do not require the exact amount of time to be spend at work as long as they get their part of work done by time. To track part-timer's activities, we have agreed to use Toggl, which allows to record time spent on particular tasks.

**On-site**

Especially during your first weeks in FlowUp, we highly recommend working in the office with many experienced colleagues that come in handy in a case of any sort of troubles. The fastest way to solve issues that randomly appear during a development is to directly speak with a person or a team responsible for the tricky part. Many of our projects combine frontend and backend, which requires regular interactions between both teams and meeting related to a design of common parts (e.g. API). Delicious coffee, regular refreshments, chilling room, desk games, friendly atmosphere and mindblowing conversations are a few of the many benefits that come with our office.

**Home office**

Work at home is based on a mutual trust. Before any longer home office, we want to see that you are able to do your job promptly and before the deadline, even without a supervisor. It is essential for our project managers to be able to rely on every member of the team to ensure their maximal productivity and stress-free environment. After proving yourself as reliable, home office is just a matter of verbal agreement of both sides.

## Communication

Communication in FlowUp is a crucial aspect of everyday work. Our main internal communication channel is Slack - we have got a unique channel for every project, team and matter regularly discussed in the office. However, there are also some clients that prefer to use Slack instead of e-mail or phone.

Every employee has its own organization e-mail ending **@flowup.cz** used in internal communication or in communication with clients. The e-mail is just one part of our GSuite, which covers almost everything needed, including a company-wide event calendar, Drive storage and Hangouts for online meetings.

Last, but not least, all code related stuff (source code itself, issues, features, requests, bugs, ...) is stored and discussed on Github.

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
- `comp: api` (high level component related to all API calls, e.g. CORS)
- `comp: product` (microservice-level component that affects the product microservice)

## Giving Feedback

Every day, we try to do a step towards perfection. It is a long way to make something work in the desired way and you can contribute by simply sharing a feedback with us. Do not be afraid to criticise and tell us what is wrong, what is good a what should we improve, we will be grateful for every tip for improvement. If you are too shy or you just prefer to keep your feedback anonymous, please, use the following form: 

- TODO: anonymous feedback form