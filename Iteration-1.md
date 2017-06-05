shell

```sh
mkdir understandRedux
cd understandRedux
yarn add redux babel-cli
yarn add babel-preset-es2015
npm start
```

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

actionCreators

```js
import { ADD_COIN, REFUND_BALANCE } from './actionTypes';

export function addCoin(value) {
  return {
    type: ADD_COIN,
    value
  };
}

export function refundBalance() {
  return {
    type: REFUND_BALANCE
  };
}

```
package.json
```json
{
  "dependencies": {
    "babel-cli": "^6.24.1",
    "redux": "^3.6.0"
  },
  "scripts": {
    "start": "babel src --out-dir lib && node lib/store.js"
  }
}

```

reducers

```js
import { ADD_COIN, REFUND_BALANCE } from './actionTypes';

const initialState = {
  inventory: [
    {
      id: 1,
      name: 'Dr Pepper',
      price: 0.75,
      onHand: 10
    },
    {
      id: 2,
      name: 'Thumbs Up!',
      price: 0.85,
      onHand: 10
    }
  ],
  bank: [
    {
      type: 'Nickle',
      value: 0.05,
      onHand: 10
    },
    {
      type: 'Dime',
      value: 0.10,
      onHand: 10
    },
    {
      type: 'Quarter',
      value: 0.25,
      onHand: 10
    }
  ],
  balance: 0
};

function addCoin(state, value) {
  let newState = Object.assign({}, state);

  newState.balance = newState.balance + value;
  return newState;
}

function refundBalance(state) {
  let newState = Object.assign({}, state);

  newState.balance = 0;
  return newState;
}

export function vendingMachine(state = initialState, action) {
  switch (action.type) {
    case ADD_COIN:
      return addCoin(state, action.value);
    case REFUND_BALANCE:
      return refundBalance(state);
    default:
      return state;
  }
}

```

.babelrc
```json

{
  "presets": ["es2015"]
}

```