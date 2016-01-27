When using Node.js, if you need to connect to a server that uses a self-signed certificate, add the following at the beginning of the code.

```js
process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0";
```