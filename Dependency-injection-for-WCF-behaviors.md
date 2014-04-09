Starting from version 3.2, this extension supports dependency injection for WCF behaviors:

config file:
```xml
<system.serviceModel>
...
  <extensions>
    <behaviorExtensions>
      <add name="yourBehaviorName" type="Ninject.Extensions.Wcf.BaseNinjectBehaviorExtensionElement+NinjectBehaviorExtensionElement`1[[YourAssembly.YourBehavior, YourAssembly]], Ninject.Extensions.Wcf" />
    </behaviorExtensions>
  </extensions>
...
</system.serviceModel>
```
When application start, set the kernel:
```C#
BaseNinjectBehaviorExtensionElement.SetKernel(yourKernel);
```
Or just use Ninject.Web.Common's bootstrapper.