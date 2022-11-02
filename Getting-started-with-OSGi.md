Eclipse Kura uses OSGi as its core technology. In short, Eclipse Kura is divided into several units that can be viewed as micro services, called Bundles. Those Bundles can be started and stopped at runtime and have associated a lifecycle and configuration properties that can be defined using some metadata. Dependency injection and bundle management is all orchestrated by the underlying OSGi engine implementation. In Kura case, [Eclipse Equinox](https://www.eclipse.org/equinox/) is used.

To get started with OSGi you can refer to the first 5 chapters of the [OSGi specification (R8)](https://docs.osgi.org/specification/osgi.core/8.0.0/) - your main reference. You might read those chapters two times in your lifetime: once you get started for the first time, and once after a while you are developing using OSGi; it will trigger an "Aha!" moment for many of the OSGi aspects and will help you understand many of the obscure errors that you will encounter. Another good resource is the book [OSGI in Action](https://www.manning.com/books/osgi-in-action).

To find out more about Declarative Service you can refer to the following articles:

- [Getting Started with OSGi Declarative Services](http://blog.vogella.com/2016/06/21/getting-started-with-osgi-declarative-services/)
- [Configuring OSGi Declarative Services](http://blog.vogella.com/2016/09/26/configuring-osgi-declarative-services/)

## Eclipse Tycho

We are currently using [Eclipse Tycho](https://github.com/eclipse-tycho/tycho) to build all of our bundles. To get started with Tycho, the following articles can be really useful:

- [Maven Tycho for building Eclipse plug-ins, OSGi bundles and Eclipse applications with the command line - Tutorial](https://www.vogella.com/tutorials/EclipseTycho/article.html)
- [Tycho Advanced by Dirk Fauth](http://blog.vogella.com/2013/01/03/tycho-advanced/)
- [OSGi – bundles / fragments / dependencies](http://blog.vogella.com/2016/02/09/osgi-bundles-fragments-dependencies/)

## More advanced topics

Many interesting articles can be found [here](http://blog.vogella.com/author/fipro/). For **internationalization**, you can refer to the following articles:

- [Eclipse Internationalization Part 1/4 – Current Situation by Dirk Fauth](http://blog.vogella.com/2013/05/03/eclipse-internationalization-part-14-current-situation-by-dirk-fauth/)
- [Eclipse Internationalization Part 2/4 – New Message Extension by Dirk Fauth and Tom Schindl](http://blog.vogella.com/2013/05/22/eclipse-internationalization-part-24-new-message-extension-by-dirk-fauth-and-tom-schindl/)
- [Eclipse Internationalization Part 3/4 – Migration by Dirk Fauth](http://blog.vogella.com/2013/06/25/eclipse-internationalization-part-34-migration-by-dirk-fauth/)
- [Eclipse Internationalization Part 4/4 – New Features by Dirk Fauth](http://blog.vogella.com/2013/08/12/eclipse-internationalization-part-44-new-features-by-dirk-fauth/)

To get started with **OSGi remote services**:

- [Getting Started with OSGi Remote Services – Bndtools Edition](http://blog.vogella.com/2022/02/28/getting-started-with-osgi-remote-services-bndtools-edition/)
- [Getting Started with OSGi Remote Services – PDE Edition](http://blog.vogella.com/2022/02/28/getting-started-with-osgi-remote-services-pde-edition/)