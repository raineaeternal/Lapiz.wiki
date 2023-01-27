## Sometimes, Zenject can fail. 
Actually, most the time. Lapiz will likely *never* crash.

Here are a few methods to figuring out issues with your Zenject bindings:

If your crash log lists something regarding liblapiz.so, like the following crash log, it's most likely a wrong binding. Try changing the location you specify, or make sure the class/method you're injecting is actually used in the location you're installing to.
```
#00 pc 00000000000f6dc8  /data/data/com.beatgames.beatsaber/files/liblapiz.so (Hook_ObstacleSaberSparkleEffectManager_Update::hook_ObstacleSaberSparkleEffectManager_Update(GlobalNamespace::Obstac
leSaberSparkleEffectManager*)+240) (BuildId: a383c2f858d903bdef86b1d0674bae03759106cb)
```