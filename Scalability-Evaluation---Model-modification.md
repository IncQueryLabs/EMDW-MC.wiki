Back to Scalability Evaluation [[main page|Scalability Evaluation]]

### CAUTION: This page is under construction and may contain false or insufficient information ##

## Model modification scenarios
There are multiple model modification scenarios based on the target of the modification. You can select the desired modification mode by specifying it in the [[properties file|Scalability Evaluation---Input property file]].

The available modification modes are the following

             | High-level | Low-level |
------------:|------------|-----------|
**Structure**| Add component <br/> Add package <br/> Move package <br/> Rename package <br/> Remove component <br/> Remove package | [Add attribute](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Model%20modification#add-attribute) <br/> [Add transition](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Model-modification/_edit#add-transition) <br/> Remove attribute <br/> RemoveTransition |
**Behavior** | - | Modify action code |

*Note: You can specify a random seed to make the modifications deterministic*

### Low level modifications

#### Add attribute
The modification will add an attribute
* to a random class in the model
* with random properties (name, type, multiplicity, isStatic)

#### Add transition
The modification will add a new transition
* between two random states of a state machine
* without a trigger

#### Remove attribute/transition
The modification will remove a random attribute/transition

#### Modify action code
`TODO`

### High level modifications

#### Copy component
You have to specify the FQN of the component to be copied

#### Delete component
You have to specify the FQN of the component to be deleted

#### Insert package to hierarchy
Create a new package inside the specified container (model/package/component) and move its contents to the new package

#### Rename component/package
A postfix will be added to the name of a random component/package