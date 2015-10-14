Back to Scalability Evaluation [main page](https://github.com/IncQueryLabs/EMDW-MC/wiki/Scalability-Evaluation)

### MONDO-SAM benchmark descriptrion

In every phase we need time and memory metrics.

#### Simple run scenario
Just run once the full transformation on the selected and scaled uml model.

##### Phases
 - Load and scale model
 - Initialize xUML-RT
 - xUML-RT to CPP QRT
 - xUML-RT to CPP component structure
 - xUML-RT to CPP body compile
 - Component code generation
 - Makefile generation
 - Runtime mapping
 - File sync

#### Run with modification scenario
Run the full transformation on the selected and scaled uml model then modify the model and run the transformation as many times as needed based on the `modification.times` property

##### Phases
 - Load and scale model
 - Initialize xUML-RT
 - xUML-RT to CPP QRT
 - Change monitor initialization
 - xUML-RT to CPP component structure
 - xUML-RT to CPP body compile
 - Component code generation
 - Makefile generation
 - Runtime mapping
 - File sync
 - Modification iteration (`maxIteration` = `modification.times`)
   - Modification
   - xUML-RT to CPP component structure
   - xUML-RT to CPP body compile
   - Component code generation
   - Makefile generation
   - File sync