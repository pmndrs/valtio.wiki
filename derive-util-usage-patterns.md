## Re-computes when unrelated properties change

With `derive`, the computation will occur if any property of the base proxy changes. Example:

```
const baseProxy = proxy({
  counter1: 0,
  counter2: 0,
  counter3: 0,
  counter4: 0
});

const countersOneAndTwoSelectors = derive({
  sum: get => get(baseProxy).counter1 + get(baseProxy).counter2
})
```

In this example even if `baseProxy.counter3` or `baseProxy.counter4` are changed, `countersOneAndTwoSelectors` will re-compute all of the keys in it.