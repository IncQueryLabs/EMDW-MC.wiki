Back to Scalability Evaluation [[main page|Scalability Evaluation]]

### CAUTION: This page is under construction and may contain false or insufficient information ##

## Model modification scenarios
There are multiple model modification scenarios based on the target of the modification. You can select the desired modification mode by specifying it in the [[properties file|Scalability Evaluation---Input property file]].

The available modification modes are the following

             | High-level | Low-level |
------------:|------------|-----------|
**Structure**| Add component <br/> Add package <br/> Move package <br/> Rename package <br/> Remove component <br/> Remove package | [Add attribute](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation---Model%20modification#add-attributes) <br/> Add transition <br/> Remove attribute <br/> RemoveTransition |
**Behavior** | - | Modify action code |

### Low level modifications

#### Add attributes
The modification will add an attribute
* to a random class in the model
* with random properties (name, type, multiplicity, isStatic)

#### Add transitions
The modification will add a new transition
* between two random states of a state machine
* without a trigger

#### Remove attributes/transitions
The modification will remove a random attribute/transition

#### Modify action code
`TODO`