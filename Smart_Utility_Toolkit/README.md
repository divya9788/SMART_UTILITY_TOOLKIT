# Smart Utility Toolkit

Lab Assignment 1 - Web Dev III (Node.js & Express Backend), Unit 1.
Built using only Node.js core modules: `process`, `fs`, `http`, `crypto`. No external packages.

## Files

- `calculator.js` - CLI calculator using `process.argv`
- `modules/isEven.js` - custom module, checks if a number is even
- `modules/logger.js` - custom module, logs messages with a timestamp
- `app.js` - imports and reuses both custom modules
- `server.js` - HTTP server with `/`, `/about`, `/contact` routes + 404 handling
- `fileManager.js` - create / read / update / delete on `test.txt` using `fs`
- `dice.js` - rolls a 6-sided dice using `crypto.randomInt()`

## How to run

```bash
# 1. Calculator
node calculator.js add 10 5
node calculator.js subtract 20 8
node calculator.js multiply 4 6
node calculator.js divide 10 0

# 2. Custom module reuse
node app.js

# 3. HTTP server (visit routes in browser or Postman)
node server.js
# http://localhost:5173/
# http://localhost:5173/about
# http://localhost:5173/contact
# http://localhost:5173/random -> 404

# 4. File manager (creates, reads, updates, deletes test.txt)
node fileManager.js

# 5. Dice roller
node dice.js
```

## Notes

- `crypto.randomInt()`  it's the module that gives cryptographically secure randomness.
- `fileManager.js` uses the async (callback) versions of `fs` methods, so the create -> read -> update -> delete steps are chained to keep execution order predictable.
