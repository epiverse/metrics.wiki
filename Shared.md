
# Shared metrics

Basic and shared metrics get their own distinct ES6 modules:
```javascript
modBasics = (await import('https://epiverse.github.io/metrics/basic.mjs'))
```
```javascript
modShared = (await import('https://epiverse.github.io/metrics/shared.mjs'))
```
remember that as with basic metrics, you can debug methods by calling them directly, for example,

```javascript
srtInd = (await import('http://localhost:8000/metrics/shared.mjs')).sortWithIndexes()
```