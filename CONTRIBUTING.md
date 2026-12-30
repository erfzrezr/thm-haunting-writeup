# Contributing

Corrections and small improvements are welcome. Some of my repositories hold only documentation, others
also hold code. The parts about code apply only where there is some.

Security vulnerabilities do **not** belong in a pull request or a public issue. See
[SECURITY.md](SECURITY.md) and use the **Report a vulnerability** button on the repository's
**Security** tab.

## What is useful

- Typos, unclear sentences and broken links. Open a pull request directly, no issue needed.
- Factual corrections: a wrong identifier, a misquoted standard, an outdated reference. Link the
  source that shows the right value.
- Bug fixes, with a test that fails without the fix.
- Larger changes, such as a new section or a new feature. Open an issue first and wait for a reply, so
  you do not write something that will not be merged.

## Making the change

1. Fork the repository and create a branch such as `docs/fix-broken-link`.
2. Make the change. Do not edit the SVG files by hand: they are generated, and the next build
   overwrites the change. Open an issue instead.
3. If you changed the text, preview the page on GitHub and check that every link you touched works.
4. If you changed code, add or update a test for any change in behaviour, and run the checks named in
   the README.
5. Open a pull request that does one thing, and say what was wrong.

Do not include real credentials, or scan output, logs, host names or IP addresses from a real system.
Test data must be synthetic. Do not include anything that gives away an active training room.

## Commit messages

One short line in the imperative, for example `docs: correct the WSTG category name` or
`fix: reject an empty vector`.

## Conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
