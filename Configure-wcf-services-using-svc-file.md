Open the svc file and add a _Factory_ attribute to the _ServiceHost_ configuration. Here you can specify the factory that shall be used for the service. There are three options:
* **Ninject.Extensions.Wcf.NinjectServiceHostFactory** is used for ordinary services
* **Ninject.Extensions.Wcf.NinjectWebServiceHostFactory** is used for REST services
* **Ninject.Extensions.Wcf.NinjectDataServiceHostFactory** is used for data services
