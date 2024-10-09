- **npm run dev:test** - it'll run webpack with watch for the test runner environment
- **npm run test:single** - when the other command is running (webpack is up), this will run the tests

Just open two terminals, let the dev:test run in one, and while development run the test:single when needed in the other teminal window.

At the beginning dev:test will last long, but once it was set up, it'll compile the modifications quickly.

You should use fdescribe and/or fit to run your specific test cases. dev:test takes about 8-10 seconds which is pretty reasonable time I think.

Added [here](https://github.com/codecombat/codecombat/pull/7754)