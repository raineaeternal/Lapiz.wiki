## Macro Summary
| Macro | Description |
| ----- | ----------- |
| [\_\_MAKE_INJECT_ATTRIBUTE(name_, isMethod_, isField_, optional_, id_)](#__make_inject_attribute) | Makes the attribute registration to lapiz for all your injection needs.
| [DECLARE_INJECT_METHOD(ret_, name_, ...)](declare_inject_method) | The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.
| [DECLARE_INJECT_METHOD_OPTIONAL(ret_, name_, ...)](#declare_inject_method_optional) | The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.
| DECLARE_INJECT_METHOD_ID(ret_, name_, id_, ...) | The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.
| DECLARE_INJECT_METHOD_ID_OPTIONAL(ret_, name_, ID_, ...) | The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.
| DECLARE_INJECT_FIELD(type_, name_) | The field(s) declared with this macro will automatically get filled when zenject instantiates these objects, resolving the types of these fields.
| DECLARE_INJECT_FIELD_OPTIONAL(type_, name_) | The field(s) declared with this macro will automatically get filled when zenject instantiates these objects, resolving the types of these fields.
| DECLARE_INJECT_FIELD_ID(type_, name_, id_) | The field(s) declared with this macro will automatically get filled when zenject instantiates these objects, resolving the types of these fields.
| DECLARE_INJECT_FIELD_ID_OPTIONAL(type_, name_, id_) | The field(s) declared with this macro will automatically get filled when zenject instantiates these objects, resolving the types of these fields.
| DECLARE_PRIVATE_FIELD(type_, name_) | 
| DECLARE_PRIVATE_FIELD_DEFAULT(type_, name_, default_) |
| DECLARE_PRIVATE_METHOD(ret, name, ...) |
| DECLARE_SERIALIZABLE_FIELD(type_, name_) |
| DECLARE_PRIVATE_SERIALIZABLE_FIELD(type_, name_) |

-----
## Macro Details
### \_\_MAKE_INJECT_ATTRIBUTE
```cpp
#define __MAKE_INJECT_ATTRIBUTE(name_, isMethod_, isField_, optional_, id_)                     \
    struct __InjectAttributeRegistration_##name_ : public ::Lapiz::Zenject::InjectAttribute {   \
        __InjectAttributeRegistration_##name_() : ::Lapiz::Zenject::InjectAttribute() {}        \
        const char* get_name() const override { return #name_; }                                \
        const char* get_id() const override { return id_; }                                     \
        bool isMethod() const override { return isMethod_; }                                    \
        bool isField() const override { return isField_; }                                      \
        bool optional() const override { return optional_; }                                    \
        Il2CppClass* get_declaringType() const override {                                       \
            return ___TargetType::___TypeRegistration::klass_ptr;                               \
        }                                                                                       \
    };                                                                                          \
    static inline __InjectAttributeRegistration_##name_ __##name_##_InjectAttributeRegistration
```
Makes the attribute registration to lapiz for all your injection needs
#### Parameters:
* `name_` -
* `isMethod_` -
* `isField_` -
* `optional_` -
* `id_` -

### DECLARE_INJECT_METHOD
```cpp
#define DECLARE_INJECT_METHOD(ret_, name_, ...)              \
__MAKE_INJECT_ATTRIBUTE(name_, true, false, false, nullptr); \
DECLARE_INSTANCE_METHOD(ret_, name_, __VA_ARGS__)
```
The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.
### DECLARE_INJECT_METHOD_OPTIONAL
```cpp
#define DECLARE_INJECT_METHOD_OPTIONAL(ret_, name_, ...)    \
__MAKE_INJECT_ATTRIBUTE(name_, true, false, true, nullptr); \
DECLARE_INSTANCE_METHOD(ret_, name_, __VA_ARGS__)
```
The method(s) declared with this macro will automatically get called when zenject instantiates these objects, having their arguments called with the resolved types.