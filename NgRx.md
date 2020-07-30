[NgRx](https://ngrx.io/) is a state management library for Angular. Inspired by Redux (and leveraging RxJS), it's designed to help keep app state changes maintainable by applying the following core principles.
- Data is stored in a single global immutable state object (**store**) acting as a single source of truth.
- Queries (**selectors**) are separated from commands (**actions**) (CQS principle) in order to maintain a uni-directional dataflow.
- New state is derived from old state in response to actions using pure functions (**reducers**).
- A separate mechanism (**effects**) is defined for side-effects (e.g. network requests).

![State management lifecycle](https://ngrx.io/generated/images/guide/store/state-management-lifecycle.png)

# 🛠️ Packages
- [@ngrx/store](https://ngrx.io/guide/store) - core library (store, reducers, actions, selectors)
- [@ngrx/store-devtools](https://ngrx.io/guide/store-devtools) - integrates with [Redux DevTools browser extension](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en)
- [@ngrx/effects](https://ngrx.io/guide/effects) - includes side-effects
- other options:
  - [@ngrx/router-store](https://ngrx.io/guide/router-store) - synchronizes store with Angular router
  - [@ngrx/entity](https://ngrx.io/guide/entity) - encapsulates normalization of data collections

# 💬 Talks
- _Storing router state_ by Vojtech Mašek ([Google slides](https://docs.google.com/presentation/d/16xgIcWnM21wdrg0mZ0nYO6NPh1sn8jNjWRW9VfqQNXY/edit?usp=sharing), [PDF](https://github.com/flowup/knowledge/raw/master/talks/router-store/slides.pdf), [repo](https://github.com/vmasek/router-store-demo))
- _NgRx effects and web sockets_ by Pavel Tobiáš ([PDF slides](https://github.com/flowup/knowledge/raw/master/talks/websockets-ngrx/slajdy.pdf), [source code](https://github.com/flowup/knowledge/tree/master/talks/websockets-ngrx))