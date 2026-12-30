# Contributing to ngx-print

Thanks for helping out! Bug reports, ideas and pull requests are all welcome.

- **Found a bug or want a feature?** [Open an issue](https://github.com/ngx-print/ngx-print/issues/new/choose).
- **Have a question?** Ask in [Discussions](https://github.com/ngx-print/ngx-print/discussions).
- **Planning a large change?** Open an issue first so we can agree on the approach.

## Set up

You need [Node.js](https://nodejs.org/) 24.

1. Fork and clone the repo.
2. Install the packages:

   ```bash
   npm ci
   ```

3. Start the demo, then open <http://localhost:4200>:

   ```bash
   npm run serve:demo
   ```

The demo uses the library source directly, so your changes show up as you save.

## Find your way around

| Path                | Contents                       |
| ------------------- | ------------------------------ |
| `src/lib`           | The library and its tests      |
| `src/public_api.ts` | Everything the package exports |
| `projects/demo`     | The demo app                   |

## Submit a change

1. Create a branch from `main`.
2. Make your change, and add or update tests in `src/lib` if behavior changes.
3. Update the README if you add or change an option.
4. Run the checks:

   ```bash
   npm run lint
   npm run test
   npm run build
   ```

5. Try printing from the demo. Tests can't open a real print dialog, so check each `printMethod` your change affects.
6. Open a pull request against `main`. Lint and tests must pass before it can be merged.

By contributing, you agree that your work is released under the [MIT License](LICENSE).
