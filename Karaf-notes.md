# Clean Karaf and OSGi state
The clean Karaf start is highly suggested in order to clean the Container persistency state and have an environment clean that can be restored using the Kura Snapshots.
It seems that many other projects that use Karaf, have a look at the OpenHab reference, suggest the clean start in order to prevent configurations mismatches during a successive start. 
Also during the various tests with Kura that sort of mismatches were seen and caused the wrong startup of the environment.

By the way, as can be seen in the Startup times section, the drawback of this option is really limited in terms of additional startup time taken.

http://karaf.apache.org/manual/latest/#_cleaning_the_karaf_state

http://karaf.apache.org/manual/latest/#_start

http://karaf.apache.org/manual/latest/#_stop

https://developer.jboss.org/thread/242208?_sscc=t

https://community.openhab.org/t/howto-manage-openhab-2-configurations/15940

# Minimal vs Standard
The "default" distribution is a "ready to use" distribution, with pre-installed features.

The "minimal" distribution is like the minimal distributions that you can find for most of Unix distributions. Only the core layer is packaged, most of the features and bundles are downloaded from Internet at bootstrap. It means that Apache Karaf minimal distribution requires an Internet connection to start correctly. The features provided by the "minimal" distribution are exactly the same as in the "default" distribution, the difference is that the minimal distribution will download the features from Internet.

A distribution can be created using the Karaf-maven-plugin, specifying the features. The distinction between standard and minimal is usually defined in the "bootFeatures" tag where you need to specify "standard" or "minimal".

Following an example of the pom file that can be used:

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>my.custom</groupId>
    <artifactId>my.distribution</artifactId>
    <version>1.0</version>
    <packaging>karaf-assembly</packaging>

    <dependencies>
        <dependency>
        <!-- scope is compile so all features (there is only one) are installed into startup.properties and the feature repo itself is not added in etc/org.apache.karaf.features.cfg file -->
            <groupId>org.apache.karaf.features</groupId>
            <artifactId>framework</artifactId>
            <version>4.0.0</version>
            <type>kar</type>
        </dependency>
        <dependency>
        <!-- scope is runtime so the feature repo is listed in etc/org.apache.karaf.features.cfg file, and features will installed into the system directory if specify in the plugin configuration -->
            <groupId>org.apache.karaf.features</groupId>
            <artifactId>standard</artifactId>
            <classifier>features</classifier>
            <type>xml</type>
            <scope>runtime</scope>
        </dependency>
        <dependency>
        <!-- scope is runtime so the feature repo is listed in etc/org.apache.karaf.features.cfg file, and features will installed into the system directory if specify in the plugin configuration -->
            <groupId>org.apache.karaf.features</groupId>
            <artifactId>spring</artifactId>
            <classifier>features</classifier>
            <type>xml</type>
            <scope>runtime</scope>
        </dependency>
    </dependencies>

    <build>
        <!-- if you want to include resources in the distribution -->
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>false</filtering>
                <includes>
                    <include>**/*</include>
                </includes>
            </resource>
            <resource>
                <directory>src/main/filtered-resources</directory>
                <filtering>true</filtering>
                <includes>
                    <include>**/*</include>
                </includes>
            </resource>
        </resources>

        <plugins>
            <!-- if you want to include resources in the distribution -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <version>2.6</version>
                <executions>
                    <execution>
                        <id>process-resources</id>
                        <goals>
                            <goal>resources</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.karaf.tooling</groupId>
                <artifactId>karaf-maven-plugin</artifactId>
                <version>4.0.0</version>
                <extensions>true</extensions>
                <configuration>
                    <!-- no startupFeatures -->
                    <bootFeatures>
                      <feature>minimal</feature>
                    </bootFeatures>
                    <installedFeatures>
                        <feature>wrapper</feature>
                        <feature>spring/4.0.7.RELEASE_1</feature>
                    </installedFeatures>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

In theory, those "standard" or "minimal" identifiers are shortcuts for a set of features.
Obviously, for a more fine-grained selection of the features to install, it is possible to specify directly which features we want to have installed https://github.com/apache/karaf/blob/master/assemblies/apache-karaf-minimal/pom.xml


```
2017-05-26 14:29:02,288 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.apache.karaf.jaas.cfg
2017-05-26 14:29:02,303 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.ops4j.pax.url.mvn.cfg
2017-05-26 14:29:02,328 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.ops4j.pax.web.cfg
2017-05-26 14:29:02,341 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.apache.karaf.command.acl.shell.cfg
2017-05-26 14:29:02,359 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.apache.karaf.command.acl.system.cfg
2017-05-26 14:29:02,381 [Start Level: Equinox Container: 20ec19a8-1f42-0017-1902-8ac43f0303bd] INFO  o.a.f.fileinstall - Creating configuration from org.apache.karaf.command.acl.jaas.cfg
2017-05-26 14:29:04,549 [pool-1-thread-1] INFO  o.a.k.f.i.s.FeaturesServiceImpl - Adding features: minimal/[4.0.5,4.0.5], kura-camel/[0.0.1.SNAPSHOT,0.0.1.SNAPSHOT], kura-runtime/[0.0.1.SNAPSHOT,0.0.1.SNAPSHOT], kura-core/[0.0.1.SNAPSHOT,0.0.1.SNAPSHOT], kura-linux-x86_64/[0.0.1.SNAPSHOT,0.0.1.SNAPSHOT], kura-web/[0.0.1.SNAPSHOT,0.0.1.SNAPSHOT], webconsole/[4.0.5,4.0.5]
2017-05-26 14:31:05,342 [pool-3-thread-4] WARN  o.o.p.u.m.i.AetherBasedResolver - Error resolving artifactorg.jledit:core:jar:0.2.1:Could not transfer artifact org.jledit:core:jar:0.2.1 from/to central (http://repo1.maven.org/maven2/): repo1.maven.org: unknown error
shaded.org.eclipse.aether.resolution.ArtifactResolutionException: Could not transfer artifact org.jledit:core:jar:0.2.1 from/to central (http://repo1.maven.org/maven2/): repo1.maven.org: unknown error
	at shaded.org.eclipse.aether.internal.impl.DefaultArtifactResolver.resolve(DefaultArtifactResolver.java:444)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.internal.impl.DefaultArtifactResolver.resolveArtifacts(DefaultArtifactResolver.java:246)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.internal.impl.DefaultArtifactResolver.resolveArtifact(DefaultArtifactResolver.java:223)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.internal.impl.DefaultRepositorySystem.resolveArtifact(DefaultRepositorySystem.java:294)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.ops4j.pax.url.mvn.internal.AetherBasedResolver.resolve(AetherBasedResolver.java:650)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.ops4j.pax.url.mvn.internal.AetherBasedResolver.resolve(AetherBasedResolver.java:598)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.ops4j.pax.url.mvn.internal.AetherBasedResolver.resolve(AetherBasedResolver.java:576)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.ops4j.pax.url.mvn.internal.AetherBasedResolver.resolve(AetherBasedResolver.java:550)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.apache.karaf.features.internal.download.impl.MavenDownloadTask.download(MavenDownloadTask.java:34)[9:org.apache.karaf.features.core:4.0.5]
	at org.apache.karaf.features.internal.download.impl.AbstractRetryableDownloadTask.run(AbstractRetryableDownloadTask.java:58)[9:org.apache.karaf.features.core:4.0.5]
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)[:1.8.0_92]
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)[:1.8.0_92]
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$201(ScheduledThreadPoolExecutor.java:180)[:1.8.0_92]
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:293)[:1.8.0_92]
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)[:1.8.0_92]
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)[:1.8.0_92]
	at java.lang.Thread.run(Thread.java:745)[:1.8.0_92]
Caused by: shaded.org.eclipse.aether.transfer.ArtifactTransferException: Could not transfer artifact org.jledit:core:jar:0.2.1 from/to central (http://repo1.maven.org/maven2/): repo1.maven.org: unknown error
	at shaded.org.eclipse.aether.connector.basic.ArtifactTransportListener.transferFailed(ArtifactTransportListener.java:43)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.connector.basic.BasicRepositoryConnector$TaskRunner.run(BasicRepositoryConnector.java:355)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.util.concurrency.RunnableErrorForwarder$1.run(RunnableErrorForwarder.java:67)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.connector.basic.BasicRepositoryConnector$DirectExecutor.execute(BasicRepositoryConnector.java:581)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.connector.basic.BasicRepositoryConnector.get(BasicRepositoryConnector.java:249)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.internal.impl.DefaultArtifactResolver.performDownloads(DefaultArtifactResolver.java:520)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.internal.impl.DefaultArtifactResolver.resolve(DefaultArtifactResolver.java:421)[4:org.ops4j.pax.url.mvn:2.4.7]
	... 16 more
Caused by: shaded.org.apache.maven.wagon.TransferFailedException: repo1.maven.org: unknown error
	at shaded.org.apache.maven.wagon.providers.http.AbstractHttpClientWagon.fillInputData(AbstractHttpClientWagon.java:1085)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.maven.wagon.providers.http.AbstractHttpClientWagon.fillInputData(AbstractHttpClientWagon.java:977)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.maven.wagon.StreamWagon.getInputStream(StreamWagon.java:116)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.maven.wagon.StreamWagon.getIfNewer(StreamWagon.java:88)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.maven.wagon.StreamWagon.get(StreamWagon.java:61)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.transport.wagon.WagonTransporter$GetTaskRunner.run(WagonTransporter.java:560)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.transport.wagon.WagonTransporter.execute(WagonTransporter.java:427)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.transport.wagon.WagonTransporter.get(WagonTransporter.java:404)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.connector.basic.BasicRepositoryConnector$GetTaskRunner.runTask(BasicRepositoryConnector.java:447)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.eclipse.aether.connector.basic.BasicRepositoryConnector$TaskRunner.run(BasicRepositoryConnector.java:350)[4:org.ops4j.pax.url.mvn:2.4.7]
	... 21 more
Caused by: java.net.UnknownHostException: repo1.maven.org: unknown error
	at java.net.Inet4AddressImpl.lookupAllHostAddr(Native Method)[:1.8.0_92]
	at java.net.InetAddress$2.lookupAllHostAddr(InetAddress.java:928)[:1.8.0_92]
	at java.net.InetAddress.getAddressesFromNameService(InetAddress.java:1323)[:1.8.0_92]
	at java.net.InetAddress.getAllByName0(InetAddress.java:1276)[:1.8.0_92]
	at java.net.InetAddress.getAllByName(InetAddress.java:1192)[:1.8.0_92]
	at java.net.InetAddress.getAllByName(InetAddress.java:1126)[:1.8.0_92]
	at shaded.org.apache.http.impl.conn.SystemDefaultDnsResolver.resolve(SystemDefaultDnsResolver.java:44)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.conn.HttpClientConnectionOperator.connect(HttpClientConnectionOperator.java:101)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.conn.PoolingHttpClientConnectionManager.connect(PoolingHttpClientConnectionManager.java:318)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.execchain.MainClientExec.establishRoute(MainClientExec.java:363)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.execchain.MainClientExec.execute(MainClientExec.java:219)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.execchain.ProtocolExec.execute(ProtocolExec.java:195)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.execchain.RetryExec.execute(RetryExec.java:86)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.execchain.RedirectExec.execute(RedirectExec.java:108)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.client.InternalHttpClient.doExecute(InternalHttpClient.java:184)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.http.impl.client.CloseableHttpClient.execute(CloseableHttpClient.java:82)[4:org.ops4j.pax.url.mvn:2.4.7]
	at org.ops4j.pax.url.mvn.internal.wagon.ConfigurableHttpWagon.execute(ConfigurableHttpWagon.java:147)[4:org.ops4j.pax.url.mvn:2.4.7]
	at shaded.org.apache.maven.wagon.providers.http.AbstractHttpClientWagon.fillInputData(AbstractHttpClientWagon.java:1000)[4:org.ops4j.pax.url.mvn:2.4.7]
	... 30 more
```

In the current build, the difference between Karaf `Standard` and `minimal` can be evaluated in about 3 MB.

# Java VM
Karaf works with both Oracle and OpenJDK.
With x86_64 systems the performances are comparable.
Unfortunately, with ARM-based systems, the Oracle JVM should be the preferred VM to use: the OpenJDK, as of today, works in interpreted mode and causes an overall slowness of the interaction. 
All the reported tests and benchmarks are performed with the Oracle JVM (1.8.0_51 for ARM, 1.8.0_92 for x86_64).

# Wrapper

The "Service Wrapper" correctly handles "user’s log outs" under Windows, service dependencies, and the ability to run services which interact with the desktop.

It also includes advanced fault detection software which monitors an application. The "Service Wrapper" is able to detect crashes, freezes, out of memory and other exception events, then automatically react by restarting Apache Karaf with a minimum of delay. It guarantees the maximum possible uptime of Apache Karaf.

http://karaf.apache.org/manual/latest/#_integration_in_the_operating_system_the_service_wrapper
http://karaf.apache.org/manual/latest/#_configuration

# Startup times
Startup times are taken from a booted Linux host invoking the Karaf startup and waiting until the Kura Web UI has booted.

## Devices used:
- ReliaGATE 10-11: TI AM3352 800MHz, 1 core Cortex-A8, with 512MB of DDR3 RAM, 4GB of eMMC
- ReliaGATE 20-25: Intel E3827, 1.75GHz Dual core, 2GB, 1333MHz, DDR3L ECC, 8GB eMMC

| Device        | First boot time| Following boot time | Boot time OSGi clean | Kura boot time (with modem) |  
| ------------- |:--------------:| -------------------:| --------------------:| --------------------------:|
| 10-11 (ARM v7 HF)        | 7 min and 30 s | 2 min and 30 s      | 3 min                | 1 min and 30 s             |
| 20-25 (x86_64)        |           55 s |                     |                      |           53 s             |

# Open items
- It seems that it's not possible to split the /data folder in order to separate Karaf persistence from OSGi persistence. What we would like is to have Karaf data to persist across reboots, while OSGi persistence kept in /tmp and lost every reboot (that matches our current setup and would help in trying to preserve the emmc);
- Wrap all Kura bundles into features;
- Test a network enabled Kura on Karaf;
- It seems, for a certain reason, that the database URI is passed instead of being read from kura.properties.

# References:
http://karaf.apache.org/manual/latest/#_using_apache_karaf_binary_distributions

http://karaf.apache.org/manual/latest/#_maven_assembly

https://github.com/apache/karaf/blob/master/assemblies/apache-karaf-minimal/pom.xml

https://community.openhab.org/t/howto-manage-openhab-2-configurations/15940

http://www.javajirawat.com/2015/09/how-to-build-offline-karaf-server.html

https://karaf.apache.org/manual/latest/