## Problems with default implementation

* There are no templates for `element at index`, `insert element at index` and `replace element at index` in any CPPSequence default implementation but since vector is a possible choice they should probably contains some.

* At the CPPClassRefAssocCollection we can use both map and set but they need different parameters (see in the table below).

template | SET parameters | MAP parameters
--- | --- | ---
add | collection, value, result | collection, **key**, value, result
clone | collection, valueType, result | collection, **keyType**, valueType, result
_contains_ | collection, **value**, result | collection, **key**, result
_count of_ | collection, **value**, result | collection, **key**, result
_remove all_ | collection, values, **valuesType**, valueType | collection, values, **keyType**, valueType


## Explanation for the map's add template

The old template was too long so we changed it to a shorter variant. There is a little explanation here because it may be difficult to understand the new version. Now we use this template:
```c++
bool $result$ = $collection$.insert(::std::make_pair($key$, $value$)).second;
```
instead of this template:
```c++
::std::pair< ::std::_Rb_tree_iterator< ::std::pair< const $keyType$, $valueType$> >, bool> __result__ = $collection$.insert(::std::make_pair($key$, $value$));
bool $result$ = __result__.second;
```
but they are essentially the same.