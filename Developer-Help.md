# Notes to help contributors and developers working with the codebase.

Help for developers:
<wiki:toc max_depth="3" />

## Cloning the source

Create your own clone to work with here:

https://code.google.com/p/jsonschema2pojo/source/checkout

Now `git clone` your new clone to create a local repository to work with.

If your interested in contributing your changes, I recommend you use [feature branches](http://nvie.com/posts/a-successful-git-branching-model/), keeping the changes in each branch tightly focused to a single feature. Branching in this way makes code review and merging into the core easier.

## Running the test suite

*jsonschema2pojo* includes both unit and integration tests. The unit test coverage is not high, instead we rely on an exhaustive set of integration tests that cover all the code generation features using example schema documents.

To compile, unit test, package, and run the integration test suite (the typical full build), use:

`mvn clean verify`

When contributing, you may often find unit tests (and TDD) helpful and you're free (and encouraged) to add unit tests. If you're adding/amending code generation features then integration tests (*end-to-end* tests that use an example schema to generate and compile Java code) **are essential**.

## Architecture of *jsonschema2pojo*

http://wiki.jsonschema2pojo.googlecode.com/git/images/uml-main.png

The **Annotator** implementations attach annotations to generated Java types for compatibility with libraries like Jackson or JSR-303.

The **!SchemaStore** caches schemas read during generation.

The **!GenerationConfig** holds all configuration values (mostly user specified) that influence type generation.

The **concrete !SchemaRule implementations** read JSON schema nodes and make calls on the `CodeModel` (and it's children) to generate Java types.

## Common contributions

### Adding a new configuration argument

Add your argument to the **!GenerationConfig** interface, you'll see that you're now required to implement your property in:

- `com.googlecode.jsonschema2pojo.maven.Jsonschema2PojoMojo` used by Maven
- `com.googlecode.jsonschema2pojo.cli.Arguments` used by the command line interface
- `com.googlecode.jsonschema2pojo.ant.Jsonschema2PojoTask` used by Ant
- `com.googlecode.jsonschema2pojo.DefaultGenerationConfig`, a convenience type used by people embedding jsonschema2pojo in their own project.

Mostly you'll document your new property using JavaDoc comments on the types above. You'll also need to update the Ant task documentation at `/jsonschema2pojo-ant/src/site/Jsonschema2PojoTask.html`.

### Modifying the Java code produced when a schema rule is present

### Adding support for a previously unsupported schema rule

### Adding an extension rule

### Adding a new annotator
