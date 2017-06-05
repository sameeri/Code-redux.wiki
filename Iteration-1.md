actionTypes

```js
export const ADD_COIN = 'ADD_COIN';
export const REFUND_BALANCE = 'REFUND_BALANCE';
export const SELECT_DRINK = 'SELECT_DRINK';
```

store

```js

import { createStore } from 'redux';
import { vendingMachine } from './reducers';

let store = createStore(vendingMachine);

console.log(store.getState());
let unsubscribe = store.subscribe(() =>
  console.log(store.getState())
);

import { addCoin, refundBalance } from './actionCreators';
store.dispatch(addCoin(0.25));
store.dispatch(addCoin(0.25));
store.dispatch(refundBalance());


unsubscribe()

```