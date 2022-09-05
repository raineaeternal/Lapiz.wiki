# Container Binding

Lapiz deviates slightly from PC's SiraUtil in the regard of how to bind stuff to the DiContainer as NewComponentOnGameObject. This is due to C++ not supporting extension methods.

```cpp
#include "lapiz/shared/utilities/ZenjectExtensions.hpp"

#include "Zenject/ConcreteIdBinderGeneric_1.hpp"
#include "Zenject/DiContainer.hpp"
#include "Zenject/FromBinderNonGeneric.hpp"

using namespace Lapiz::Zenject;

void Lapiz::Installers::MenuInstaller::InstallBindings() {
    auto container = get_Container();

    ZenjectExtenstions::FromNewComponentOnNewGameObject(
        container->BindInterfacesAndSelfTo<Lapiz::UI::LapizExampleFlowCoordinator*>()
        )->AsSingle()->NonLazy();

    ZenjectExtenstions::FromNewComponentOnNewGameObject(
        container->Bind<Lapiz::UI::LapizExampleViewController*>()
    )->AsSingle();
}
```
