# Dispatching

When defining your [routes](#routing) micro-framework style:

```js
router.get('it', (req, res) => {
  doAsync(() => {
    moreAsync(it => {
      res.send(it);
    });
  });
});
```

A router-file can quickly grow large. I therefore like to separate my end-points (the middleware that actually does the responding) into ["action" files](/Avaq/node-server-skeleton/wiki/folder-structure#action-structure).

In order to replace the common pattern that arises:

```js
router.get('/it', (req, res, next) => require('actions/it/read')(req, res).fork(next, res.send));
```

There is `framework/dispatch`:

```js
import dispatch from '../framework/dispatch';
router.get('/it', dispatch('actions/it/read'));
```