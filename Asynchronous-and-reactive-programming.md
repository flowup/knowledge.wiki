Client-side programming is asynchronous by nature, as changes to UI state are prompted by user events, network responses, etc. The most common ways of handling events are:
- callback functions (used to be the only way, e.g. via `addEventListener`),
- [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) (now built into ECMAScript, including `async`/`await` syntax),
- Observable pattern (more expressive, currently reliant on 3rd party implementations, e.g. [RxJS](https://rxjs-dev.firebaseapp.com/guide/overview)).

# 😇 Promises

## 📖 Documentation
- [constructing new Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
- handling Promises:
  - [`.then` and `.catch`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)
  - [`async`/`await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [Promise synchronization](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)

# ⏩ RxJS

## 📖 Documentation
- [official docs](https://rxjs-dev.firebaseapp.com/guide/overview)
- [RxJS operators](https://www.learnrxjs.io/learn-rxjs/operators)
- [RxJS Subjects](https://rxjs-dev.firebaseapp.com/guide/subject)
- [RxJS marbles](https://rxmarbles.com/)

## 🎥 Courses
- [Reactive JS: Are you ready for the next big paradigm shift?](https://www.udemy.com/course/reactive-js-getting-ready-for-the-next-big-paradigm-shift/) - Udemy course (ask for credentials)

## 💬 Talks
- _You don't need RxJS ... but it f**king helps_ by Pavel Tobiáš ([PDF slides](https://github.com/flowup/knowledge/raw/master/talks/rx-chart/slides.pdf), [source code](https://github.com/flowup/knowledge/tree/master/talks/rx-chart))
- _NgRx effects and web sockets_ by Pavel Tobiáš ([PDF slides](https://github.com/flowup/knowledge/raw/master/talks/websockets-ngrx/slajdy.pdf), [source code](https://github.com/flowup/knowledge/tree/master/talks/websockets-ngrx))

## 🔨 Workshops
- _RxJS operators and observable chain_ by Jan Strapek ([Google slides](https://docs.google.com/presentation/d/1IaUE5zZj3GftqOSByA4im8ckPCocnsJj85HUSv8kbFM/edit#slide=id.p), [PDF](https://github.com/flowup/knowledge/raw/master/workshops/rxjs-operators/slides.pdf))