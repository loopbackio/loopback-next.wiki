# Architecture

Acceptance, functional, integration, unit, etc and what falls under what always ends up being different depending on who you're talking to. To simplify the organization, we structure the test dir into two directories: `test/black-box` and `test/white-box` which are unambiguous.

- Black box: tests where you care about the internals -- tests that are written inside-out
- White box: tests where you don't care about the internals -- tests that are written outside-in

## Runner

Mocha

## Assertion Library

Chai

## Linter

- ESLint
- TSLint

# Infrastructure

- Travis for Mac/Linux
- AppVeyor for Windows