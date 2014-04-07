Selfhosting of WCF services is based on Ninject.Web.Common.SelfHosting. To use it you have to follow the [documentation](https://github.com/ninject/Ninject.Web.Common/wiki/Setting-up-a-self-hosted-web-application) of this package.

Once this is done you can define WCF service configurations using the static methods on NinjectWcfConfiguration. The simplest variant is to specify what factory shall by used for a service type

```C#
    NinjectWcfConfiguration.Create<TimeService, NinjectServiceSelfHostFactory>();
    NinjectWcfConfiguration.Create<TimeWebService, NinjectWebServiceSelfHostFactory>();
```

There are two factories you can choose from:
* **NinjectServiceSelfHostFactory** is for normal web services
* **NinjectWebServiceSelfHostFactory** can be used for REST web services

# Configure the service host using code
There are other overloads that allow to configure the service host by specifying an action that is executed when the service host is created.

```C#
    NinjectWcfConfiguration.Create<TimeService, NinjectServiceSelfHostFactory>(
        servicehost => servicehost.AddServiceEndpoint( ... ));
```

# Configure the service host using App.config
The WCF services can be configured using the usual way in the <services> section of the App.config