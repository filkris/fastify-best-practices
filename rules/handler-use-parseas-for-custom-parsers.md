---
title: Use the `parseAs` Option to Simplify Custom Content-Type Parsers
impact: HIGH
impactDescription: Avoids manual stream handling, reducing boilerplate and potential errors.
tags: handler, parsing, stream
---

## Use the `parseAs` Option to Simplify Custom Content-Type Parsers

**Impact: HIGH (Avoids manual stream handling, reducing boilerplate and potential errors.)**

When adding a custom content-type parser, use the `parseAs` option to let Fastify handle the stream aggregation. By setting `parseAs` to `'string'` or `'buffer'`, you avoid manually handling stream `'data'` and `'end'` events. Your parser function will receive the complete, buffered body, which is simpler and less error-prone.

**Incorrect (Manually handling the payload stream is verbose and requires you to implement body size limits yourself):**

```javascript
const fastify = require('fastify')();

fastify.addContentTypeParser('application/x-yaml', (request, payload, done) => {
  let data = '';
  payload.on('data', chunk => {
    data += chunk;
  });
  payload.on('end', () => {
    try {
      const parsed = require('yaml').parse(data);
      done(null, parsed);
    } catch (err) {
      done(err);
    }
  });
});
```

**Correct (Using `{ parseAs: 'string' }` lets Fastify handle the stream and body limits, simplifying the parser logic):**

```javascript
const fastify = require('fastify')();

fastify.addContentTypeParser('application/x-yaml', { parseAs: 'string' }, (req, body, done) => {
  try {
    const parsed = require('yaml').parse(body);
    done(null, parsed);
  } catch (err) {
    err.statusCode = 400;
    done(err, undefined);
  }
});
```

Reference: [Fastify Docs - Content-Type Parser](https://fastify.dev/docs/latest/Reference/ContentTypeParser/)
