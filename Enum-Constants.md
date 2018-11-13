An enum constant is the same as an integral constant (`std::integral_constant<int, 4>`) but for enums. They make it possible to create objects that store values available at compile time.


### Current Usage

Right now it’s used to map `EncodingType`s to supperted data types as well as to encoded segment classes. Both mappings are used to instantiate templates in various situations. So for example the map from encoding type to supported data types ensures that the template method in segment encoders is instantiated with all supported types. The other map is needed to resolve the type of encoded segments.


### Other Potential Use Cases 

A general example of where integral constants and potentially enum constants can be applied is called tag dispatching. Tag dispatching means overloading method or functions not only for various types but also for individual values. Let’s say we decide to have several data types with the same underlying type. For example we could add the new type `Date` which is just an `int32_t`. The advantage would be that our segment templates would not be compiled twice.

```c++
using int32_t = int;
class Date;

enum class DataType { Int, Date };
auto data_types = make_tuple(
    make_pair(enum_c<DataType::Int>, type_c<int32_t>),
    make_pair(enum_c<DataType::Date>, type_c<int32_t>));
```

This is how our definition could look like. At the moment, we have specialised implementations for data types in several classes (e.g. `AggregateTraits`). We don’t use the enum there to decide what to do, but the actual types. This wouldn’t be possible anymore. What we could do instead, is use the enums using tag-dispatching. We could update `resolve_data_type` to output `enum_constant`s instead of `hana::basic_type`s and then do the following:

```c++
auto segment = std::shared_ptr<BaseValueSegment>{ ... };

resolve_data_type(data_type, [&](auto data_type_c) {
  process(data_type_c, segment);
});


void process(enum_constant<DataType::Int>, std::shared_ptr<BaseValueSegment> base_segment) {
  auto segment = std::static_pointer_cast<ValueSegment<int32_t>>(base_segment);

  // process segment as integer
}

void process(enum_constant<DataType::Date>, std::shared_ptr<BaseValueSegment> base_segment) {
  auto segment = std::static_pointer_cast<ValueSegment<int32_t>>(base_segment);

  // process segment as date
}
```
