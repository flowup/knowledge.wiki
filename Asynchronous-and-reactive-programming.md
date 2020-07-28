Client-side programming is asynchronous by nature, as changes to UI state are prompted by user events, network responses, etc. The most common ways of handling events are:
- callback functions (used to be the only way, e.g. via `addEventListener`),
- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) (now built into ECMAScript, including `async`/`await` syntax),
- Observable pattern (more expressive, currently reliant on 3rd party implementations, e.g. [RxJS](https://rxjs-dev.firebaseapp.com/guide/overview)).

# 😇 Promises
- [constructing new Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
- handling Promises:
  - [`.then` and `.catch`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
  - [`async`/`await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [Promise synchronization](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)

# ⏩ RxJS
- [official docs](https://rxjs-dev.firebaseapp.com/guide/overview)
- [RxJS operators](https://www.learnrxjs.io/learn-rxjs/operators)
- [RxJS Subjects](https://rxjs-dev.firebaseapp.com/guide/subject)
- [RxJS marbles](https://rxmarbles.com/)
- [Reactive JS: Are you ready for the next big paradigm shift?](https://www.udemy.com/course/reactive-js-getting-ready-for-the-next-big-paradigm-shift/) - Udemy course (ask for credentials)