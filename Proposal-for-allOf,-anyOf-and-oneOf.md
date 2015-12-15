# Overview

This is a proposal for the implementation of `oneOf`, `anyOf` and `allOf`.  It is broken into a set of rules for rewriting schemas containing `allOf` and `anyOf` types into simpler schemas and a method for deserializing `oneOf` rules into the correct type.  These rules are specified in a high level way and a set of problematic schemas are included to provide details.

__NOTE:__ `not` is not considered in this proposal.  Suggestions on how to handle that keyword are welcome.

# Schema Rewriting

Since `allOf` and `anyOf` deal in the composition of types, they could be handled by rewriting the types containing them, so that they no longer appear in the schema.  Once this is done, the existing rules for type generation could be employed.  The rules here are specified loosely, since some schema combinations could lead to combinatoric type problems.  For instance, an `allOf` containing several `oneOf`s could result in a cross product type operation happening.  See the Problematic Schemas section for examples. 

## `allOf` Rules

- 'description`: the union of the `description` properties, joined with ` and `.
- 'javaInterfaces': the intersection of the input `javaInterface` array.
- 'extends': the intersection of the input `extends` properties.  This should consider the most specific common superclasses.  
- 'properties': the union of the properties.
- 'required':
  - for booleans, the logical or of the 'required' properties.
  - for arrays, the union of the 'required' arrays.
- 'type': the common type or `null` if the types differ.

## `anyOf` Rules

- 'description`: the union of the `description` properties, joined with ` or `
- 'javaInterfaces': the union of the input `javaInterface` arrays.
- 'extends': the intersection of the input `extends` properties.  This should consider superclasses.  
- 'properties': the union of the properties.
- 'required':
  - for booleans, the logical and of the 'required' properties.
  - for arrays, the intersection of the 'required' arrays.
- 'type': the common type or the schema becomes a `oneOf` with values for each type.