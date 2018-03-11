## Using Async
### Async looping

As described in [this SO answer](https://stackoverflow.com/a/37576787/3833314), you can't use a simple `forEach` when doing async operation within the iterations. Eighter use `for ... of ...` (which is ugly and often forbiden by lint) or utilize the `Promise.all`

```
  await definitions.forEach(async (definition) => {
    const result = /* ... */;
    const outfile = /* ... */;

    await promisify(writeFile)(outfile, result, 'utf-8');
  });
```


```
  await Promise.all(definitions.map(async (definition) => {
    const result = /* ... */;
    const outfile = /* ... */;

    return promisify(writeFile)(outfile, result, 'utf-8'); // use return instead of await (so the Promise wont get thrown away)
  }));
```