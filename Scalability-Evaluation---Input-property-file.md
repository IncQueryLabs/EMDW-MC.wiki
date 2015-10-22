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
`modification.times`                                 | how many rounds of modificationare needed (int) | __0__
`modification.scope`                                 | how many components should be involved in modifications (int) | __1__
`modification.lowlevel.behavioral.actioncode`        | how many modifications are needed (int) | __0__
`modification.lowlevel.structural.attribute.add`     | how many modifications are needed (int) | __0__
`modification.lowlevel.structural.attribute.remove`  | how many modifications are needed (int) | __0__
`modification.lowlevel.structural.transition.add`    | how many modifications are needed (int) | __0__
`modification.lowlevel.structural.transition.remove` | how many modifications are needed (int) | __0__
`modification.highlevel.component.add`               | how many modifications are needed (int) | __0__
`modification.highlevel.component.remove`            | how many modifications are needed (int) | __0__
`modification.highlevel.package.add`                 | how many modifications are needed (int) | __0__
`modification.highlevel.package.move`                | how many modifications are needed (int) | __0__
`modification.highlevel.package.remove`              | how many modifications are needed (int) | __0__
`modification.highlevel.package.rename`              | how many modifications are needed (int) | __0__

#### Example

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

Note: there is a [sample properties file](https://github.com/IncQueryLabs/EMDW-MC/blob/master/tests/com.incquerylabs.emdw.cpp.performance.test/samples/performancetest_sample.properties) in the performance test project.