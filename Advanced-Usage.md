# Advanced Usage

## Chain Multiple Animations
```js
Animate(box, {...}).from({...}).to({...}).start().onCompleted(() => {
  Animate(box, {...}).from({...}).to({...}).start();
});
```

## Real-time Status Monitoring
```js
Animate(el, {...})
  .from({...})
  .to({...})
  .onStatus((status) => console.log(status), 100)
  .start();
```

## Infinite Animations
```js
Animate(el, { iterations: Infinity })
  .from({ rotate: '0deg' })
  .to({ rotate: '360deg' })
  .start();
```
