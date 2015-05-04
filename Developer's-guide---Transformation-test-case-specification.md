# Testing model transformations

## Basic concepts
### Source instance model
In this case, the source instance model is a pre-prepared instance model, which is transformed by the transformation method under test. It is purpose built for every test case, aiming to trigger the tested functionality. 
### Target instance model
The target instance model contains the result of the transformation and in each test case it is compared to an expected result. In some cases, the target instance model is prepared to some extent by the test case itself. This is necessary during mapping test cases, as the effects (or lack of them) of other transformation mappings could affect the test results.
### Transformation mapping
Model-to-model transformations consist of numerous transformation mappings. These mapping define, that a certain typed element(s) in the source model should be transformed to a given target model element(s).
## Types of transformation tests
### Mapping tests
As stated previously, model transformations are basically a set of mappings between source and target model elements. Transformation mapping tests check if the transformation implements these mapping according to its specification. Mapping tests can be loosely regarded as unit tests for model transformations.
### Integration tests
Similar to regular software testing, integration tests also play an important role in the field of testing model transformations as well. These integration test specify more complex source and expected target models, which cover the functionality of multiple mappings

# Test case header template
Test specification --> created from individual test case specifications which follow a certain form. Test case specifications --> javadoc header comments
## Short textual description of the test case
## Source instance model specification
## Expected target instance model specification
# EMDW-MC transformation test projects:



