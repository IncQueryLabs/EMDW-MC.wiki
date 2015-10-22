Back to Scalability Evaluation [main page](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation)

### Input property file's definition

#### General properties
 Property | Description | Default value
-----------------------------------------------------|-------------------------------------|:--------:
`input.model.path`                                   | a valid path to the input uml model | 
`random.seed`                                        | seed for random which will define the modifiable elements (long) | __0__
`compilebody`                                        | body compilation is needed (bool) | __true__

#### Model multiplication properties
 Property | Description | Default value
-----------------------------------------------------|-------------------------------------|:--------:
`multiplication.componentinside`                     | how many times should we multiplicate components' inside (int) | __0__
`multiplication.components`                          | how many times should we multiplicate components (int) | __0__


#### Modification phase properties
Property | Description | Default value
-----------------------------------------------------|-------------------------------------|:--------:
 how many rounds of modificationare needed (int)                  | `modification.times`                                 | __0__
 how many components should be involved in modifications (int)    | `modification.scope`                                 | __1__
 how many modifications are needed (int)                          | `modification.lowlevel.behavioral.actioncode`        | __0__
 how many modifications are needed (int)                          | `modification.lowlevel.structural.attribute.add`     | __0__
 how many modifications are needed (int)                          | `modification.lowlevel.structural.attribute.remove`  | __0__
 how many modifications are needed (int)                          | `modification.lowlevel.structural.transition.add`    | __0__
 how many modifications are needed (int)                          | `modification.lowlevel.structural.transition.remove` | __0__
 how many modifications are needed (int)                          | `modification.highlevel.component.add`               | __0__
 how many modifications are needed (int)                          | `modification.highlevel.component.remove`            | __0__
 how many modifications are needed (int)                          | `modification.highlevel.package.add`                 | __0__
 how many modifications are needed (int)                          | `modification.highlevel.package.move`                | __0__
 how many modifications are needed (int)                          | `modification.highlevel.package.remove`              | __0__
 how many modifications are needed (int)                          | `modification.highlevel.package.rename`              | __0__

#### Example
There is a [sample properties file](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/com.incquerylabs.emdw.cpp.performance.test/samples/performancetest_sample.properties) in the performance test project.
```properties
input.model.path = c:/tests/model1.uml
multiplication.componentinside = 0
multiplication.components = 16
modification.lowlevel.structural.attribute.add = 4
modification.lowlevel.structural.attribute.remove = 2
modification.lowlevel.structural.transition.add = 1
modification.times = 4
modification.scope = 2
compilebody = true
```