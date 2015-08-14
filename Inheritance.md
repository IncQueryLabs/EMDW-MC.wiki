## Includes
Direct includes are necessary to super classes (details: [wiki](Includes))



## Inheritance
Possibilities for superclass:
 - With simple name
```C++
namespace GeneralizationTest{
namespace Component{

class D : public A, public C {
...
}
}
}
```
 - With qualified name
```C++
namespace GeneralizationTest{
namespace Component{

class D : public ::GeneralizationTest::Component::A, public ::GeneralizationTest::Component::C {
...
}
}
}
```



## Constructor
Possibilities for calling superclass's constructor:
 - With simple name
```C++
::GeneralizationTest::Component::D::D() : A(), C() {
    _instances.push_back(this);
    bool result = true;
}
```
 - With qualified name
```C++
::GeneralizationTest::Component::D::D() : ::GeneralizationTest::Component::A::A(), ::GeneralizationTest::Component::C::C() {
    _instances.push_back(this);
    bool result = true;
}
```



### Important information
If the superclass have a default constructor (constructor with no parameter) it is not necessery to be specified in the initialization list.

One of the super class's constructors always will be called in the child class (if there is a default constructor in the super class it does not be specified).