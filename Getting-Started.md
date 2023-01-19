# Creating A Manager
For this example, we will create a class to manage our UI that Zenject will handle. Start off by creating a new custom type for our class:
```cpp
#include "custom-types/shared/macros.hpp"
#include "lapiz/shared/macros.hpp"
#include "Zenject/IInitializable.hpp"

#define INTERFACES { classof(::Zenject::IInitializable *) }

__DECLARE_TYPE_WRAPPER_INHERITANCE(ExampleMod::Managers, UIManager, 
Il2CppTypeEnum::IL2CPP_TYPE_CLASS, Il2CppObject, "ExampleMod::Managers", INTERFACES, 0, nullptr, 

)

#undef INTERFACES
```
Next, let's override the `Initialize()` method that we inherit from `IInitializable`. This is where we will run our code to handle the UI. We will also declare the fields that will store our dependencies.
```cpp
// include/UI/UIManager.hpp
#include "custom-types/shared/macros.hpp"
#include "lapiz/shared/macros.hpp"
#include "Zenject/IInitializable.hpp"

#include "GlobalNamespace/MainFlowCoordinator.hpp"
#include "UI/UIFlowCoordinator.hpp"

#define INTERFACES { classof(::Zenject::IInitializable *) }

#define GET_METHOD(method) \
il2cpp_utils::il2cpp_type_check::MetadataGetter<&method>::get()

__DECLARE_TYPE_WRAPPER_INHERITANCE(ExampleMod::Managers, UIManager, 
Il2CppTypeEnum::IL2CPP_TYPE_CLASS, Il2CppObject, "ExampleMod::Managers", INTERFACES, 0, nullptr, 
    
    DECLARE_PRIVATE_FIELD(::GlobalNamespace::MainFlowCoordinator *, _mainFlowCoordinator);
    DECLARE_PRIVATE_FIELD(::ExampleMod::UI::UIFlowCoordinator *, _uiFlowCoordinator);

    DECLARE_OVERRIDE_METHOD(void, Initialize, GET_METHOD(::Zenject::Initializable::Initialize));

)

#undef INTERFACES
```
Now, we need to create a way for Zenject to inject our dependencies into our `UIManager`. We have two (2) options to do this: Inject Constructor or Inject Method. In this example, we will use an Inject Constructor. To do this, we just define a constructor, with our dependencies as parameters:
```cpp
// include/UI/UIManager.hpp
#include "custom-types/shared/macros.hpp"
#include "lapiz/shared/macros.hpp"
#include "Zenject/IInitializable.hpp"

#include "GlobalNamespace/MainFlowCoordinator.hpp"
#include "UI/UIFlowCoordinator.hpp"

#define INTERFACES { classof(::Zenject::IInitializable *) }

#define GET_METHOD(method) \
il2cpp_utils::il2cpp_type_check::MetadataGetter<&method>::get()

__DECLARE_TYPE_WRAPPER_INHERITANCE(ExampleMod::Managers, UIManager, 
Il2CppTypeEnum::IL2CPP_TYPE_CLASS, Il2CppObject, "ExampleMod::Managers", INTERFACES, 0, nullptr, 
    
    DECLARE_PRIVATE_FIELD(::GlobalNamespace::MainFlowCoordinator *, _mainFlowCoordinator);
    DECLARE_PRIVATE_FIELD(::ExampleMod::UI::UIFlowCoordinator *, _uiFlowCoordinator);

    DECLARE_CTOR(ctor, ::GlobalNamespace::MainFlowCoordinator *mainFlowCoordinator,
                 ::ExampleMod::UI::UIFlowCoordinator *uiFlowCoordinator);

    DECLARE_OVERRIDE_METHOD(void, Initialize, GET_METHOD(::Zenject::Initializable::Initialize));

)

#undef INTERFACES
```
And finally we will add a field for our `MenuButton` that we will add and a method to show our `FlowCoordinator` called `ShowFlow()`:
```cpp
// include/UI/UIManager.hpp
#include "custom-types/shared/macros.hpp"
#include "lapiz/shared/macros.hpp"
#include "Zenject/IInitializable.hpp"

#include "GlobalNamespace/MainFlowCoordinator.hpp"
#include "UI/UIFlowCoordinator.hpp"

#include "bsml/shared/BSML/MenuButtons/MenuButton.hpp"

#define INTERFACES { classof(::Zenject::IInitializable *) }

#define GET_METHOD(method) \
il2cpp_utils::il2cpp_type_check::MetadataGetter<&method>::get()

__DECLARE_TYPE_WRAPPER_INHERITANCE(ExampleMod::Managers, UIManager, 
Il2CppTypeEnum::IL2CPP_TYPE_CLASS, Il2CppObject, "ExampleMod::Managers", INTERFACES, 0, nullptr, 
    
    DECLARE_PRIVATE_FIELD(::GlobalNamespace::MainFlowCoordinator *, _mainFlowCoordinator);
    DECLARE_PRIVATE_FIELD(::ExampleMod::UI::UIFlowCoordinator *, _uiFlowCoordinator);
    DECLARE_PRIVATE_FIELD(::BSML::MenuButton *, _menuButton);

    DECLARE_CTOR(ctor, ::GlobalNamespace::MainFlowCoordinator *mainFlowCoordinator,
                 ::ExampleMod::UI::UIFlowCoordinator *uiFlowCoordinator);

    DECLARE_OVERRIDE_METHOD(void, Initialize, GET_METHOD(::Zenject::Initializable::Initialize));

    DECLARE_INSTANCE_METHOD(void, ShowFlow);

)

#undef INTERFACES
```
That's all the declaration work done! Next we need to define our class:
```cpp
// src/UI/UIManager.cpp
#include "UI/SettingsUI.hpp"
#include "HMUI/ViewController_AnimationDirection.hpp"
#include "bsml/shared/BSML.hpp"

DEFINE_TYPE(ExampleMod::UI, UIManager);

namespace ExampleMod::UI {
    void UIManager::ctor(::GlobalNamespace::MainFlowCoordinator *mainFlowCoordinator,
                    ::ExampleMod::UI::UIFlowCoordinator *uiFlowCoordinator) {
        _mainFlowCoordinator = mainFlowCoordinator;
        _uiFlowCoordinator = uiFlowCoordinator;
        _menuButton = BSML::MenuButton::Make_new("ExampleMod", "Example", std::bind(&UIManager::ShowFlow, this));
    }

    void UIManager::ShowFlow() {
        _mainFlowCoordinator->YoungestChildFlowCoordinatorOrSelf()
            ->PresentFlowCoordinator(_uiFlowCoordinator, nullptr,
                                     ::HMUI::ViewController::AnimationDirection::Horizontal,
                                     false, false);
    }

    void ExampleMod::UI {
        ::BSML::Register::RegisterMenuButton(_menuButton);
    }
}
```
