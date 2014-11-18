## 1. Use a feature branch, they make pull requests easier

## 2. Run the test suite

*jsonschema2pojo* includes both unit and integration tests. The unit test coverage is not high, instead we rely on an exhaustive set of integration tests that cover all the code generation features using example schema documents.

To compile, unit test, package, and run the integration test suite (the typical full build), use:

`mvn clean verify`

When contributing, you may often find unit tests (and TDD) helpful and you're free (and encouraged) to add unit tests. If you're adding/amending code generation features then integration tests (*end-to-end* tests that use an example schema to generate and compile Java code) **are essential**.

## 3. Rebase and keep a clean log

Rebase your commits into logical chunks, without errors. Force-push to your feature branch after you have rebased.