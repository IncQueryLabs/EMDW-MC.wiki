Back to Scalability Evaluation [main page](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation)

### Input property file's definition

#### Properties and their values
 - `input.model.path`: a valid path to the input uml model
 - `multiplication.componentinside`: how many times should we multiplicate components' inside (int)
 - `multiplication.components`: how many times should we multiplicate components (int)
 - `modification.type`: possible values:
   - `SMALL_STRUCTURE__ATTRIBUTE__ADD`
   - `SMALL_STRUCTURE__ATTRIBUTE__REMOVE`
   - `SMALL_STRUCTURE__TRANSITION__ADD`
   - `SMALL_STRUCTURE__TRANSITION__REMOVE`
   - `SMALL_BEHAVIOR__ACTION_CODE`
   - `HIGH_LEVEL__COMPONENT__ADD`
   - `HIGH_LEVEL__COMPONENT__REMOVE`
   - `HIGH_LEVEL__PACKAGE__ADD`
   - `HIGH_LEVEL__PACKAGE__MOVE`
   - `HIGH_LEVEL__PACKAGE__REMOVE`
   - `HIGH_LEVEL__PACKAGE__RENAME`
 - `modification.times`: how many modifications are needed (int)
 - `compilebody`: body compilation is needed (bool)

#### Example
```properties
input.model.path = c:/tests/model1.uml
multiplication.componentinside = 42
multiplication.components = 42
modification.type = SMALL_STRUCTURE__ATTRIBUTE__ADD
modification.times = 42
compilebody = true
```