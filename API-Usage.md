#### **• Initialize API**
To interact with the Duino Coin API with duco.js you still need to create a variable with the below code:

```js
const api = new Duco({
    username: 'axorax'
});
```

*Note: We used 'api' for the variable name here instead of 'miner' to make it easier for the reader to understand but using the variable name 'miner' will also work.*

#### **• Catch error in getting data**

```js
api.get('shop')
.then(data => {
    console.log(data)
}).catch((error) => {
    console.log(error)
})
```

The above code shows how to catch errors in getting data. Don't focus on the `api.get('shop')` part it is described below. You can do this to catch in all the interactions with the API.

The error catching part won't be showed in the other code examples to keep the code shorter and easier to understand.

#### **• Get data about a user**

```js
api.get()
.then(data => {
    console.log(data)
})
```

#### **• Get data about a user (Method - 2)**

```js
api.get('user')
.then(data => {
    console.log(data)
})
```

This will give less information than using `api.get()`

#### **• Get all Duino Coin statistics**

```js
api.get('stats')
.then(data => {
    console.log(data)
})
```

#### **• Get all non-hidden pools**

```js
api.get('pools')
.then(data => {
    console.log(data)
})
```

#### **• Get balance of a user**

```js
api.get('balance')
.then(data => {
    console.log(data)
})
```

#### **• Get all miners of a user**

```js
api.get('miners')
.then(data => {
    console.log(data)
})
```

#### **• Get all transactions of a user**

```js
api.get('transactions')
.then(data => {
    console.log(data)
})
```

#### **• Get latest transactions of a user**

```js
api.get('latestTransactions')
.then(data => {
    console.log(data)
})
```

#### **• Get data from transaction hash**

```js
api.get('hash', '1437cfdcd0dadf286d10a0cf03a61d2e77c089e8')
.then(data => {
    console.log(data)
})
```

#### **• Get data from transaction id**

```js
api.get('id', 1251235)
.then(data => {
    console.log(data)
})
```

#### **• Check user's password**

```js
api.auth({
    password: 'testing'
})
.then(data => {
    console.log(data)
})
```

#### **• Get all items available in the shop**

```js
api.get('shop')
.then(data => {
    console.log(data)
})
```

#### **• Buy an item from the shop**

```js
api.buy({
    item: <numeric-value-of-item>,
    password: 'your-password'
})
.then(data => {
    console.log(data)
})
```

#### **• Send duco to someone**

```js
api.send({
    password: 'your-password',
    recipient: 'revox',
    amount: 1,
    memo: 'duco.js'
})
```

#### **• Exchange duco for another crypto currency**

```js
api.exchange({
    password: 'your-password',
    email: 'your-email',
    type: 'ex-type',
    amount: 15000,
    coin: 'crypto-currency-you-want',
    address: 'your-crypto-wallet-address'
})
```