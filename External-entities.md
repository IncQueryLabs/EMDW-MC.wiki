## Using external entities

External entities can be used in two different ways. The first is to implement the specified methods in the generated files, the second is to provide an implementation as external c++ header and body files.

### Implement methods in the generated file

If you leave the `ExternalHeaderLocation` and `ExternalNamespace` properties empty, then you must
implement the specified methods of the external class in the generated `[Class name].cc` file.

#### Note
If you use this method, the implementation files can be overwritten by the code generator.

#### Example
If there is an external entity `Logger` with a single operation `log(String message)` in the model, leave the properties of the stereotype empty (or null)

![Specify the properties of the stereotype](./images/mc/externalEntityPropertiesEmpty.png)

and provide the implementation of the method in the generated `Logger.cc` file

**[project root]/src/mode/component/Logger.cc**
```c++
void (::model::component::Logger::log)(::std::string message) {
	// Write your code here
	::std::out << message << ::std::endl;
}
```

### Implement methods in external files
If you would like to use an implementation of the external class that is independent from the generated code, then you must do the following things:
* provide a `.hh` and a `.cc` file which contains the implementations
* specify the `ExternalHeaderLocation` and `ExternalNamespace` properties of the applied `ExternalEntity` stereotype
  * the external header location is the path of the provided header relative to the generated `Makefile`
  * the external namespace is the fully qualified name of the namespace (or class) containing the implemented methods
* add the location of your `.cc` file containing the implementations to the `Makefile` where asked in the comments

#### Example
If there is an external entity `Logger` with a single operation `log(String message)` in the model, the properties of the stereotype must be set

![Specify the properties of the stereotype](./images/mc/externalEntityPropertiesFilled.png)

Furthermore the external implementation must be provided

**[project root]/src/external_implementations/external_logger.hh**
```c++
#include <string>
namespace external_util {
	class external_logger{
	public:
		static void log(::std::string);
	};
}
```

**[project root]/src/external_implementations/external_logger.cc**
```c++
#include "external_logger.hh"
#include <iostream>

void ::external_util::external_logger::log(::std::string message){
	::std::cout << message << ::std::endl;
}
```

and the location of your `.cc` implementation file must be added to the `Makefile`.

**[project root]/src/Makefile**
```Makefile
[...]
SOURCES := $(wildcard *.cc)
# Add external code location here
# SOURCES += $(wildcard [PATH TO EXTERNAL CODE]/*.cc)
SOURCES += $(wildcard external_implementations/*.cc)
OBJECTS := $(SOURCES:%.cc=%.o)
BINARY := eatf.out
[...]
```
