
# Shared metrics

Basic and shared metrics get their own distinct ES6 modules:
```javascript
modBasics = (await import('https://epiverse.github.io/metrics/basic.mjs'))
```
```javascript
modShared = (await import('https://epiverse.github.io/metrics/shared.mjs'))
```