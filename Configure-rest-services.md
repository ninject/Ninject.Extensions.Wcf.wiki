Rest services can either by configured using using [svc files](https://github.com/ninject/ninject.extensions.wcf/wiki/Configure-wcf-services-using-svc-file) and configure it in the web.config or you can add the routes manually in the global.asax

For the later add a RegisterRoutes method to the global.asax like this:

<pre class="syntax brush-csharp">
```text
private void RegisterRoutes()
{
    // We replace WebServiceHostFactory with NinjectWebServiceHostFactory so Ninject can handle creation of
    // the services using the Ninjection kernel for each inbound request.
    // RouteTable.Routes.Add(new ServiceRoute("Service1", new WebServiceHostFactory(), typeof(Service1)));
    RouteTable.Routes.Add(new ServiceRoute("Service1", new NinjectWebServiceHostFactory(), typeof(Service1)));
}
```
</pre>

If you derive from NinjectHttpApplication then call this method like this:

<pre class="syntax brush-csharp">
```text
protected override void OnApplicationStarted()
{
    base.OnApplicationStarted();
    RegisterRoutes();
}
```
</pre>

If you use App_Start to configure Ninject then call it like this:

<pre class="syntax brush-csharp">
```text
void Application_Start(object sender, EventArgs e)
{
    RegisterRoutes();
}
```
</pre>