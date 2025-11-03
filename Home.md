Welcome to the metrics wiki!

### Basic

Let's start by defining a ES6 module at [basic.mjs](https://epiverse.github.io/metrics/basic.mjs) for basic metrics, like Euclidean Distance. 

```javascript
https://epiverse.github.io/metrics/basic.mjs
```
We can now import this module, or any individual basic metric:

```javascript
euclid = (await import('https://epiverse.github.io/metrics/basic.mjs')).euclid
```
