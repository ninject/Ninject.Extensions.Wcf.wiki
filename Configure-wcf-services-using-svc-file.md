Open the svc file and add a _Factory_ attribute to the _ServiceHost_ configuration. Here you can specify the factory that shall be used for the service. There are three options:
* _Ninject.Extensions.Wcf.NinjectServiceHostFactory_ is used for ordinary services
* _Ninject.Extensions.Wcf.NinjectWebServiceHostFactory_ is used for REST services
* _Ninject.Extensions.Wcf.NinjectDataServiceHostFactory_ is used for data services
