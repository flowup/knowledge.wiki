# Minimum Knowledge Gained in Successful FE Internship

## JavaScript
- everything listed in ES2015+ workshop slides
- Node, NPM, `package.json` (basic understanding)

## TypeScript
- basics (type annotations; primitive types and `void`)
- enums and union types
- classes (`private` and `readonly` qualifiers; using decorators)
- interfaces, generics, mapped types

## Angular
- project setup and maintanance (Angular CLI, `.angular-cli.json`)
- modules
  - Angular vs TypeScript modules
  - declaration, provision, export, import
- components
  - databinding
  - usage of common directives (`*ngIf`, `*ngFor`, `[ngClass]`, `[ngStyle]`)
  - inputs, outputs; implementation of 2-way-binding
  - using getters for state minimization; using setters for optimization
- services
  - basics (reactive design and implementation; provision and injection)
- reactive forms
  - building (using `FormBuilder` and without it) and binding
  - management (setting and getting state, subscription)
  - using and implementing validators
  - custom controls (`ControlValueAccesor` implementation)
- pipes
  - usage and implementation
  
## Asynchronous and Reactive Mechanisms
- basics of Promises (manual creation; creation from Observables)
- creation of Observables (`from[Event|Promise]`, `of`, `pipe`)
- (un-)subscription (`[un]subscribe`, `takeUntil`, `async`)
- common observable operators (`map`, `filter`, `switchMap`, `combineLatest`, `debounce`, ...)
- `Subject`, `ReplaySubject`, `BehaviorSubject`

## NgRx
- ability to design useful state models
- ability to implement action classes, reducers, effects and selectors
- chaining with other observables; subscription (`subscribe`/`async`); dispatching

## Styling
- CSS basics (common CSS3 selectors and properties)
- flexbox layout and absolute/relative positioning
- transitions
- common SCSS features (nesting, variables, mixins, compile-time expressions)

## Principles, Paradigms, Architectures and Habits
- knowledge of commonly used design/implementation patterns at FlowUp
- active knowledge of functional constructs in JS/TS
- intuitive theoretical understanding of:
  - OOP basics (classes, encapsulation, inheritance, polymorphism)
  - smart and dumb components
  - observer pattern and reactive programming
  - flux pattern