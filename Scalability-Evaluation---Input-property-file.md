Back to Scalability Evaluation [main page](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation)

### Input property file's definition

#### Properties and their values
 - `input.model.path`: a valid path to the input uml model
 - `random.seed`: seed for random which will define the modifiable elements (long), default: __0__
 - `multiplication.componentinside`: how many times should we multiplicate components' inside (int); default: __1__
 - `multiplication.components`: how many times should we multiplicate components (int); default: __1__
 - `modification.times`: how many rounds of modificationare needed (int); default: __0__
 - `modification.scope`: how many components should be involved in modifications (int); default: __1__
 - `modification.lowlevel.behavioral.actioncode`: how many modifications are needed (int); default: __0__
 - `modification.lowlevel.structural.attribute.add`: how many modifications are needed (int); default: __0__
 - `modification.lowlevel.structural.attribute.remove`: how many modifications are needed (int); default: __0__
 - `modification.lowlevel.structural.transition.add`: how many modifications are needed (int); default: __0__
 - `modification.lowlevel.structural.transition.remove`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.component.add`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.component.remove`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.package.add`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.package.move`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.package.remove`: how many modifications are needed (int); default: __0__
 - `modification.highlevel.package.rename`: how many modifications are needed (int); default: __0__
 - `compilebody`: body compilation is needed (bool); default: __true__

#### Example
```properties
input.model.path = c:/tests/model1.uml
multiplication.componentinside = 42
multiplication.components = 42
modification.lowlevel.structural.attribute.add = 4
modification.lowlevel.structural.attribute.remove = 2
modification.lowlevel.structural.transition.add = 1
modification.highlevel.package.remove = 2
modification.times = 1
modification.scope = 2
compilebody = true
```