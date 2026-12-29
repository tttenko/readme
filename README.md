```java


********************************************************
Starting prm-ai-backend
Date: 2026-12-28T12:28:22+0000
********************************************************
Picked up _JAVA_OPTIONS: -XX:MaxRAMPercentage=70 -XX:MinRAMPercentage=70 -XX:InitialRAMPercentage=70 -Dfile.encoding=UTF-8 -Duser.timezone=Europe/Moscow -Djava.net.preferIPv4Stack=true -Dcom.sun.management.jmxremote=false -Dspring.cloud.kubernetes.client.namespace=prm-ift-brain -Dspring.config.import=file:/var/run/configmaps/application-openshift-ift-enablers.yml,configtree:/var/run/tls/
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::loadLibrary has been called by io.netty.util.internal.NativeLibraryUtil in an unnamed module (jar:nested:/opt/prm-ai-backend/prm-ai-backend.jar/!BOOT-INF/lib/netty-common-4.2.20.Final.jar!/)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

####################################################################################################
________                         ________ ____      ______              ______             _________
___  __ \_____________ ___       ___/   | __(_)     ___  /_______ _________  /___________________  /
__  /_/ /_  ___/_  __ `__ \________/ /| | _/ /________  __ \  __ `/  ___/_  //_/  _ \_  __ \  __  /
_  ____/_  /   _  / / / / //______/ ___ | / /_/_____/  /_/ / /_/ // /__ _  ,<  /  __/  / / / /_/ /
/_/     /_/    /_/ /_/ /_/       /_/  |_|/_/        /_.___/\__,_/ \___/ /_/|_| \___//_/ /_/\__,_/
####################################################################################################
2026-12-28 15:29:04.581  WARN 1 --- [           main] o.s.c.k.commons.config.NamedSourceData   : Failure in reading named sources
2026-12-28 15:29:04.687  WARN 1 --- [           main] o.s.c.k.commons.config.ConfigUtils       : Operation: [list]  for kind: [ConfigMap]  with name: [null]  in namespace: [prm-ift-brain]  failed.. Ignoring.

io.fabric8.kubernetes.client.KubernetesClientException: Operation: [list]  for kind: [ConfigMap]  with name: [null]  in namespace: [prm-ift-brain]  failed.
	at io.fabric8.kubernetes.client.KubernetesClientException.launderThrowable(KubernetesClientException.java:139)
	at io.fabric8.kubernetes.client.dsl.internal.BaseOperation.list(BaseOperation.java:482)
	at io.fabric8.kubernetes.client.dsl.internal.BaseOperation.list(BaseOperation.java:448)
	at io.fabric8.kubernetes.client.dsl.internal.BaseOperation.list(BaseOperation.java:101)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8SourcesBatchRead.lambda$strippedConfigMaps$0(Fabric8SourcesBatchRead.java:66)
	at java.base/java.util.concurrent.ConcurrentHashMap.computeIfAbsent(Unknown Source)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8SourcesBatchRead.strippedConfigMaps(Fabric8SourcesBatchRead.java:65)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigUtils.configMapsByName(Fabric8ConfigUtils.java:85)
	at org.springframework.cloud.kubernetes.fabric8.config.NamedConfigMapContextToSourceDataProvider$1.dataSupplier(NamedConfigMapContextToSourceDataProvider.java:67)
	at org.springframework.cloud.kubernetes.commons.config.NamedSourceData.compute(NamedSourceData.java:64)
	at org.springframework.cloud.kubernetes.fabric8.config.NamedConfigMapContextToSourceDataProvider.lambda$get$0(NamedConfigMapContextToSourceDataProvider.java:70)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigMapPropertySource.lambda$getSourceData$0(Fabric8ConfigMapPropertySource.java:52)
	at java.base/java.util.Optional.map(Unknown Source)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigMapPropertySource.getSourceData(Fabric8ConfigMapPropertySource.java:52)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigMapPropertySource.<init>(Fabric8ConfigMapPropertySource.java:46)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigMapPropertySourceLocator.getPropertySource(Fabric8ConfigMapPropertySourceLocator.java:73)
	at org.springframework.cloud.kubernetes.commons.config.CommonPropertySourceLocator.lambda$locate$1(CommonPropertySourceLocator.java:66)
	at java.base/java.lang.Iterable.forEach(Unknown Source)
	at org.springframework.cloud.kubernetes.commons.config.CommonPropertySourceLocator.locate(CommonPropertySourceLocator.java:65)
	at org.springframework.cloud.kubernetes.commons.config.ConfigMapPropertySourceLocator.locate(ConfigMapPropertySourceLocator.java:26)
	at org.springframework.cloud.kubernetes.fabric8.config.Fabric8ConfigMapPropertySourceLocator.locate(Fabric8ConfigMapPropertySourceLocator.java:59)
	at org.springframework.cloud.bootstrap.config.PropertySourceLocator.locateCollection(PropertySourceLocator.java:50)
	at org.springframework.cloud.bootstrap.config.PropertySourceLocator.locateCollection(PropertySourceLocator.java:46)
	at org.springframework.cloud.kubernetes.commons.config.CommonPropertySourceLocator.locateCollection(CommonPropertySourceLocator.java:85)
	at org.springframework.cloud.kubernetes.commons.config.ConfigMapPropertySourceLocator.locateCollection(ConfigMapPropertySourceLocator.java:26)
	at org.springframework.cloud.bootstrap.config.PropertySourceBootstrapConfiguration.doInitialize(PropertySourceBootstrapConfiguration.java:121)
	at org.springframework.cloud.bootstrap.config.PropertySourceBootstrapConfiguration.initialize(PropertySourceBootstrapConfiguration.java:111)
	at org.springframework.boot.SpringApplication.applyInitializers(SpringApplication.java:609)
	at org.springframework.boot.SpringApplication.prepareContext(SpringApplication.java:379)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:308)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1354)
	at org.springframework.boot.SpringApplication.run(SpringApplication.java:1343)
	at ru.sber.prm.ApplicationKt.main(Application.kt:17)
	at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(Unknown Source)
	at java.base/java.lang.reflect.Method.invoke(Unknown Source)
	at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:94)
	at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:52)
	at org.springframework.boot.loader.launch.PropertiesLauncher.main(PropertiesLauncher.java:565)
Caused by: java.io.IOException: Failed to create SSL connection
	at io.fabric8.kubernetes.client.dsl.internal.OperationSupport.waitForResult(OperationSupport.java:504)
	at io.fabric8.kubernetes.client.dsl.internal.BaseOperation.list(BaseOperation.java:480)
	... 36 common frames omitted
Caused by: javax.net.ssl.SSLHandshakeException: Failed to create SSL connection
	at io.vertx.core.net.impl.tcp.ChannelProvider$1.userEventTriggered(ChannelProvider.java:142)
	at io.netty.channel.AbstractChannelHandlerContext.fireUserEventTriggered(AbstractChannelHandlerContext.java:324)
	at io.netty.handler.ssl.SslUtils.handleHandshakeFailure(SslUtils.java:513)
	at io.netty.handler.ssl.SslHandler.setHandshakeFailure(SslHandler.java:2067)
	at io.netty.handler.ssl.SslHandler.channelInactive(SslHandler.java:1225)
	at io.netty.channel.AbstractChannelHandlerContext.fireChannelInactive(AbstractChannelHandlerContext.java:251)
	at io.netty.channel.DefaultChannelPipeline$HeadContext.channelInactive(DefaultChannelPipeline.java:1466)
	at io.netty.channel.DefaultChannelPipeline.fireChannelInactive(DefaultChannelPipeline.java:918)
	at io.netty.channel.AbstractChannel$AbstractUnsafe$6.run(AbstractChannel.java:676)
	at io.netty.util.concurrent.AbstractEventExecutor.runTask(AbstractEventExecutor.java:148)
	at io.netty.util.concurrent.AbstractEventExecutor.safeExecute(AbstractEventExecutor.java:141)
	at io.netty.util.concurrent.SingleThreadEventExecutor.runAllTasks(SingleThreadEventExecutor.java:535)
	at io.netty.channel.SingleThreadIoEventLoop.run(SingleThreadIoEventLoop.java:228)
	at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:1214)
	at io.netty.util.internal.ThreadExecutorMap$2.run(ThreadExecutorMap.java:74)
	at io.netty.util.concurrent.FastThreadLocalRunnable.run(FastThreadLocalRunnable.java:30)
	at java.base/java.lang.Thread.run(Unknown Source)
Caused by: io.netty.channel.StacklessClosedChannelException
	at io.netty.handler.ssl.SslHandler.channelInactive(ChannelHandlerContext)(Unknown Source)
	Suppressed: io.netty.handler.ssl.StacklessSSLHandshakeException: Connection closed while SSL/TLS handshake was in progress
		at io.netty.handler.ssl.SslHandler.channelInactive(Unknown Source)

2026-12-28 15:29:04.782  WARN 1 --- [           main] o.s.c.k.c.c.CommonPropertySourceLocator  : Failed to load source: { config-map name : 'Optional[cms-backend]', namespace : 'Optional.empty', prefix : '[ConfigUtils.Prefix@fee881 name = 'DEFAULT']' }
2026-12-28 15:29:04.881  INFO 1 --- [           main] ru.sber.prm.ApplicationKt                : The following 2 profiles are active: "kubernetes", "openshift-ift-enablers"
2026-12-28 15:29:24.984  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFAULT mode.
2026-12-28 15:29:26.881  INFO 1 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 1795 ms. Found 49 JPA repository interfaces.
2026-12-28 15:29:33.580  INFO 1 --- [           main] o.s.cloud.context.scope.GenericScope     : BeanFactory id=555985e8-efad-3ca9-9fa1-c0224877b844
2026-12-28 15:29:42.785  INFO 1 --- [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 8080 (http)
2026-12-28 15:29:42.980  INFO 1 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-12-28 15:29:42.981  INFO 1 --- [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0.27]
2026-12-28 15:29:43.482  INFO 1 --- [           main] b.w.c.s.WebApplicationContextInitializer : Root WebApplicationContext: initialization completed in 38396 ms
2026-12-28 15:29:47.883  INFO 1 --- [           main] liquibase.integration                    : Liquibase did not run because 'shouldRun' property was set to false on liquibase Liquibase Spring bean.
2026-12-28 15:29:49.389  INFO 1 --- [           main] org.hibernate.orm.jpa                    : HHH008540: Processing PersistenceUnitInfo [name: default]
2026-12-28 15:29:50.283  INFO 1 --- [           main] org.hibernate.orm.core                   : HHH000001: Hibernate ORM core version 7.4.15.Final
2026-12-28 15:29:50.384  WARN 1 --- [           main] org.hibernate.orm.deprecation            : HHH90000021: Encountered deprecated setting [javax.persistence.validation.mode], use [jakarta.persistence.validation.mode] instead
2026-12-28 15:29:53.687  INFO 1 --- [           main] o.h.e.boot.internal.EnversServiceImpl    : Envers integration enabled? : true
2026-12-28 15:29:56.391  INFO 1 --- [           main] o.s.o.j.p.SpringPersistenceUnitInfo      : No LoadTimeWeaver setup: ignoring JPA class transformer
2026-12-28 15:29:56.788  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2026-12-28 15:29:58.798  INFO 1 --- [           main] com.zaxxer.hikari.pool.HikariPool        : HikariPool-1 - Added connection org.postgresql.jdbc.PgConnection@8a325ca
2026-12-28 15:29:58.882  INFO 1 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2026-12-28 15:29:59.980  WARN 1 --- [           main] org.hibernate.orm.deprecation            : HHH90000025: PostgreSQLDialect does not need to be specified explicitly using 'hibernate.dialect' (remove the property setting and it will be selected by default)
2026-12-28 15:30:00.279  INFO 1 --- [           main] org.hibernate.orm.connections.pooling    : HHH10001005: Database info:
	Database JDBC URL [jdbc:postgresql://tsled-prmai0001.prm-ift-brain.svc.cluster.local:28861/prm_ai_db?sslmode=disable&currentSchema=prm_ai&targetServerType=master&prepareThreshold=0]
	Database driver: PostgreSQL JDBC Driver
	Database dialect: PostgreSQLDialect
	Database version: 15.15
	Default catalog/schema: prm_ai_db/prm_ai
	Autocommit mode: undefined/unknown
	Isolation level: READ_COMMITTED [default READ_COMMITTED]
	JDBC fetch size: none
	Pool: DataSourceConnectionProvider
	Minimum pool size: undefined/unknown
	Maximum pool size: undefined/unknown
2026-12-28 15:30:06.582  INFO 1 --- [           main] o.h.e.c.i.m.AuditMetadataGenerator       : Adding properties for entity: ru.sber.prm.entity.InitiativeFinancialEffectEntity
2026-12-28 15:30:18.988  INFO 1 --- [           main] org.hibernate.orm.core                   : HHH000489: No JTA platform available (set 'hibernate.transaction.jta.platform' to enable JTA platform integration)
2026-12-28 15:30:19.085  INFO 1 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2026-12-28 15:30:22.391  INFO 1 --- [           main] o.s.d.j.r.query.QueryEnhancerFactories   : Hibernate is in classpath; If applicable, HQL parser will be used.
2026-12-28 15:31:26.789  INFO 1 --- [           main] eAuthenticationProviderManagerConfigurer : Global AuthenticationManager configured with AuthenticationProvider bean with name authenticationProvider
2026-12-28 15:31:28.386  INFO 1 --- [           main] r.s.p.a.security.SecurityConfiguration   : Authentication providers order: [ru.sber.prm.auth.security.provider.CustomAuthenticationProvider]
2026-12-28 15:31:28.389  INFO 1 --- [           main] r.s.p.a.security.SecurityConfiguration   : ApiKeyPreAuthFilter DISABLED (urlsPresent=false, feignPresent=false)
2026-12-28 15:31:28.982  WARN 1 --- [           main] o.s.s.c.a.web.builders.WebSecurity       : You are asking Spring Security to ignore Or [PathPattern [/api], PathPattern [/internal/**], PathPattern [/swagger-ui/**], PathPattern [/v3/api-docs/**], PathPattern [/error]]. This is not recommended -- please use permitAll via HttpSecurity#authorizeHttpRequests instead.
2026-12-28 15:31:38.780  INFO 1 --- [           main] o.s.b.a.e.web.EndpointLinksResolver      : Exposing 1 endpoint beneath base path '/actuator'
2026-12-28 15:31:39.697  INFO 1 --- [           main] o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
2026-12-28 15:31:40.085  INFO 1 --- [           main] ru.sber.prm.ApplicationKt                : Started ApplicationKt in 184.893 seconds (process running for 196.605)
2026-12-28 15:31:40.185  WARN 1 --- [           main] o.s.core.events.SpringDocAppInitializer  : SpringDoc /v3/api-docs endpoint is enabled by default. To disable it in production, set the property 'springdoc.api-docs.enabled=false'
2026-12-28 15:31:40.185  WARN 1 --- [           main] o.s.core.events.SpringDocAppInitializer  : SpringDoc /swagger-ui.html endpoint is enabled by default. To disable it in production, set the property 'springdoc.swagger-ui.enabled=false'
2026-12-28 15:35:00.014  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 15:35:19.184  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 15:35:19.294  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 15:35:19.380  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 15:35:20.379  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=1084 мс
2026-12-28 15:40:00.008  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 15:40:01.379  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 15:40:06.183  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 15:40:06.185  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 15:40:06.185  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 15:40:06.186  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 15:40:09.079  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 15:40:09.681  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 15:40:09.682  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 15:40:09.692  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 15:40:10.564  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 15:40:10.564  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 15:40:10.565  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 15:40:10.565  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 15:40:10.575  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 15:40:20.984  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 15:40:20.992  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 15:40:20.993  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 15:40:21.109  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=116 мс
2026-12-28 15:45:00.006  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 15:45:00.099  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 15:45:00.284  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 15:45:17.619  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 15:45:17.695  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 15:45:17.696  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 15:45:17.880  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=184 мс
2026-12-28 15:50:00.019  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 15:50:00.935  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 15:50:00.936  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 15:50:00.937  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 15:50:00.937  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 15:50:00.946  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 15:50:15.278  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 15:50:15.287  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 15:50:15.288  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 15:50:15.411  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=124 мс
2026-12-28 15:50:15.489  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 15:50:15.697  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 15:50:18.842  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 15:50:18.843  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 15:50:18.843  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 15:50:18.844  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 15:50:24.313  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 15:50:24.327  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 15:50:24.327  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 15:55:00.015  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 15:55:11.811  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 15:55:11.882  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 15:55:11.883  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 15:55:11.993  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=111 мс
2026-12-28 16:00:00.007  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:00:29.056  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:00:29.096  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 16:00:29.200  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 16:00:29.385  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:00:29.789  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:00:32.883  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:00:32.884  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:00:32.884  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:00:32.885  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:00:35.505  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 16:00:35.522  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:00:35.522  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:00:35.530  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:00:35.530  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:00:35.601  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=71 мс
2026-12-28 16:00:35.609  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:00:36.252  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:00:36.252  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:00:36.253  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:00:36.253  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:05:00.016  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:05:00.017  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:05:00.092  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=75 мс
2026-12-28 16:05:00.100  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:05:13.874  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:10:00.006  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:10:00.007  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:10:00.040  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=34 мс
2026-12-28 16:10:00.087  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:10:01.014  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:10:01.015  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:10:01.015  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:10:01.015  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:10:01.024  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:10:12.410  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:10:12.482  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:10:12.895  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:10:15.934  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:10:15.935  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:10:15.935  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:10:15.935  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:10:18.488  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 16:10:18.502  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:10:18.502  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:15:00.016  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 16:15:00.034  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 16:15:00.043  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:15:10.259  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:15:10.267  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:15:10.267  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:15:10.301  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=34 мс
2026-12-28 16:20:00.006  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:20:00.008  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:20:00.096  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=89 мс
2026-12-28 16:20:00.104  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:20:13.157  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:20:13.165  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:20:13.773  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:20:13.774  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:20:13.774  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:20:13.774  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:20:13.783  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:20:13.896  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:20:17.360  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:20:17.360  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:20:17.360  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:20:17.361  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:20:19.373  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 16:20:19.388  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:20:19.388  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:25:00.007  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:25:13.342  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:25:13.358  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:25:13.359  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:25:13.489  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=130 мс
2026-12-28 16:30:00.008  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 16:30:00.027  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 16:30:00.081  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:30:00.082  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:30:00.198  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=116 мс
2026-12-28 16:30:00.379  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:30:15.561  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:30:15.583  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:30:16.070  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:30:16.070  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:30:16.071  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:30:16.071  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:30:16.078  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:30:16.288  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:30:20.111  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:30:20.112  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:30:20.112  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:30:20.113  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:30:22.083  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 16:30:22.101  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:30:22.101  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:35:00.005  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:35:00.006  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:35:00.038  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=33 мс
2026-12-28 16:35:00.097  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:35:10.246  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:40:00.006  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:40:00.094  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:40:03.248  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:40:03.249  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:40:03.249  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:40:03.250  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:40:06.127  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=2, total=2
2026-12-28 16:40:06.139  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:40:06.140  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:40:06.147  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:40:06.555  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:40:06.556  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:40:06.556  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:40:06.556  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:40:06.572  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:40:06.573  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:40:06.603  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=30 мс
2026-12-28 16:40:06.610  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:40:14.905  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:45:00.006  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 16:45:00.029  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 16:45:00.086  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:45:00.087  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:45:00.117  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=30 мс
2026-12-28 16:45:00.184  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:45:14.444  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:50:00.009  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 16:50:00.183  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 16:50:03.362  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:50:03.362  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 16:50:03.363  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 16:50:03.363  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 16:50:05.756  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 16:50:05.771  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 16:50:05.772  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 16:50:05.779  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:50:15.087  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:50:15.095  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 16:50:15.760  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 16:50:15.761  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 16:50:15.761  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 16:50:15.761  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 16:50:15.783  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:50:15.784  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:50:15.817  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=34 мс
2026-12-28 16:55:00.005  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 16:55:10.119  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 16:55:10.137  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 16:55:10.179  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 16:55:10.280  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=142 мс
2026-12-28 17:00:00.006  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:00:00.088  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:00:03.543  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:00:03.544  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 17:00:03.544  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 17:00:03.544  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:00:06.466  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 17:00:06.482  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:00:06.483  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:00:06.495  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:00:06.496  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:00:06.523  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=28 мс
2026-12-28 17:00:06.589  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:00:39.249  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:00:39.258  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:00:39.743  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:00:39.744  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 17:00:39.744  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 17:00:39.744  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:00:39.752  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 17:00:39.768  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 17:05:00.005  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:05:00.007  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:05:00.042  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=37 мс
2026-12-28 17:05:00.050  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:05:11.519  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:10:00.006  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:10:17.284  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:10:17.295  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:10:17.296  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:10:17.402  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=106 мс
2026-12-28 17:10:17.410  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:10:17.515  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:10:20.575  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:10:20.576  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 17:10:20.577  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 17:10:20.577  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:10:23.392  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 17:10:23.411  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:10:23.412  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:10:23.421  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:10:23.779  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:10:23.780  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 17:10:23.780  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 17:10:23.780  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:15:00.005  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:15:00.006  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:15:00.041  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=35 мс
2026-12-28 17:15:00.049  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 17:15:00.100  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 17:15:00.109  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:15:10.943  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:20:00.006  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:20:14.844  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:20:14.852  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:20:14.853  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:20:14.892  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=40 мс
2026-12-28 17:20:14.908  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:20:15.645  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:20:15.646  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 17:20:15.647  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 17:20:15.647  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:20:15.655  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:20:15.701  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:20:36.102  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:20:36.103  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 17:20:36.103  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 17:20:36.103  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:20:36.430  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:20:36.431  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : No updated initiatives found in Jira
2026-12-28 17:20:36.431  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:20:36.431  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:25:00.015  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:25:14.451  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:25:14.458  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:25:14.459  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:25:14.490  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=31 мс
2026-12-28 17:30:00.007  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:30:00.009  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:30:00.038  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=31 мс
2026-12-28 17:30:00.083  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:30:00.196  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:30:03.772  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:30:03.773  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 17:30:03.773  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 17:30:03.773  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:30:04.168  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:30:04.168  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : No updated initiatives found in Jira
2026-12-28 17:30:04.168  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:30:04.168  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:30:04.188  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:30:05.316  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:30:05.317  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 17:30:05.317  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 17:30:05.317  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:30:05.327  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:30:18.978  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:30:18.986  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 17:30:19.004  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 17:35:00.005  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:35:00.007  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:35:00.041  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=35 мс
2026-12-28 17:35:00.102  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:35:12.867  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:37:45.704  INFO 1 --- [nio-8080-exec-3] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2026-12-28 17:37:45.780  INFO 1 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2026-12-28 17:37:45.784  INFO 1 --- [nio-8080-exec-3] o.s.web.servlet.DispatcherServlet        : Completed initialization in 4 ms
2026-12-28 17:37:58.886  WARN 1 --- [nio-8080-exec-5] ration$PageModule$WarningLoggingModifier : Serializing PageImpl instances as-is is not supported, meaning that there is no guarantee about the stability of the resulting JSON structure!
	For a stable JSON structure, please use Spring Data's PagedModel (globally via @EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO))
	or Spring HATEOAS and Spring Data's PagedResourcesAssembler as documented in https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html#core.web.pageables.

2026-12-28 17:37:59.581  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process Create draft' with user=273: starting...
2026-12-28 17:38:01.681  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process Create draft' with user=273: successfully processed
2026-12-28 17:38:02.294  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:03.186  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:03.487  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:03.684  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:10.520  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:10.584  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:10.673  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:13.737  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:13.750  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:13.834  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:17.333  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:17.348  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:17.483  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:17.684  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:17.794  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:17.882  INFO 1 --- [nio-8080-exec-8] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:20.114  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:20.282  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:20.388  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:21.964  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:21.989  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:22.083  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:23.467  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:23.491  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:23.681  INFO 1 --- [nio-8080-exec-6] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:24.111  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:24.184  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:24.284  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:24.481  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:24.582  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:24.682  INFO 1 --- [nio-8080-exec-8] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:27.152  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:27.183  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:27.261  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:28.818  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:28.883  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:28.981  INFO 1 --- [nio-8080-exec-6] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:30.244  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:30.259  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:30.329  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:32.617  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:32.686  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:32.781  INFO 1 --- [nio-8080-exec-8] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:35.151  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:35.167  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:35.258  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:40.478  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:40.494  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:40.582  INFO 1 --- [nio-8080-exec-6] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:41.710  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:41.732  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:41.979  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:43.526  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:43.699  INFO 1 --- [nio-8080-exec-3] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:43.882  INFO 1 --- [nio-8080-exec-8] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:50.150  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:50.188  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:50.272  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:54.960  INFO 1 --- [nio-8080-exec-6] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:54.980  INFO 1 --- [nio-8080-exec-6] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:55.064  INFO 1 --- [io-8080-exec-10] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:55.583  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:55.687  INFO 1 --- [nio-8080-exec-9] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:55.780  INFO 1 --- [nio-8080-exec-8] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:56.182  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:56.292  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:56.377  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:56.723  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:38:56.743  INFO 1 --- [nio-8080-exec-4] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:38:56.855  INFO 1 --- [nio-8080-exec-1] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:38:59.963  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: starting...
2026-12-28 17:39:00.086  INFO 1 --- [nio-8080-exec-2] ru.sber.prm.service.draft.DraftService   : Request 'process patch update draft' with user=273: successfully processed
2026-12-28 17:39:00.182  INFO 1 --- [nio-8080-exec-7] ru.sber.prm.service.draft.DraftService   : Request 'process Get draft' with user=273: starting...
2026-12-28 17:39:00.384  INFO 1 --- [nio-8080-exec-5] ru.sber.prm.service.draft.DraftService   : Request 'process Create agent by draft' with user=273: starting...
2026-12-28 17:39:00.990  INFO 1 --- [nio-8080-exec-5] .p.s.AiAgentQualityGateService$Companion : create or update agent quality gate for agent with ids 2464: successfully processed
2026-12-28 17:40:00.005  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:40:00.191  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:40:03.527  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:40:03.528  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : No updated monitoring Tasks found in Jira
2026-12-28 17:40:03.528  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=0, existing=0, skipped=0, archived=0, affectedAgents=0, jiraErrorCount=0
2026-12-28 17:40:03.528  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:40:03.965  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:40:03.965  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : No updated initiatives found in Jira
2026-12-28 17:40:03.965  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:40:03.966  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:40:03.984  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:40:04.892  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=0, total=0
2026-12-28 17:40:04.893  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=0, total=0, jiraErrorCount=0
2026-12-28 17:40:04.893  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : No new initiatives found in Jira
2026-12-28 17:40:04.893  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=0, existing=0, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:40:04.901  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:40:19.425  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:40:19.432  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:40:19.432  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents

--- Проверка вех (Quality Gates) для эпика CROSSGOAL-168386 ---
Созданные задачи: 0
Всего вех в справочнике: 31
Найдено недостающих вех: 31
2026-12-28 17:42:30.604  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=131171 мс
2026-12-28 17:45:00.006  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:45:06.360  INFO 1 --- [nio-8080-exec-4] .s.a.AnnotationAsyncExecutionInterceptor : More than one TaskExecutor bean found within the context, and none is named 'taskExecutor'. Mark one of them as primary or name it 'taskExecutor' (possibly as an alias) in order to use it for async processing: [metaAiObjectsImportExecutor, taskScheduler]
2026-12-28 17:45:06.389  INFO 1 --- [cTaskExecutor-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=manual
2026-12-28 17:45:06.390  INFO 1 --- [cTaskExecutor-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:45:06.593  INFO 1 --- [cTaskExecutor-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Start send updated from jira_change for agent 2464 with scheduler start time 2026-12-28T14:45:06.494870495
2026-12-28 17:45:15.710  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:45:15.719  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Синхронизация Пульт → Jira пропущена, запуск=cron, блокировка JiraSyncScheduler занята
2026-12-28 17:45:15.793  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Starting metrics values transfer
2026-12-28 17:45:15.882  INFO 1 --- [   scheduling-1] MetricsValuesTransferScheduler$Companion : Metrics values transfer completed: updated=0, skipped=1434
2026-12-28 17:47:12.179  INFO 1 --- [cTaskExecutor-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Finish send updated from jira_change for agent 2464 with scheduler start time 2026-12-28T14:45:06.494870495
2026-12-28 17:47:12.181  INFO 1 --- [cTaskExecutor-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=manual, длительность=125792 мс
2026-12-28 17:50:00.006  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Started importing new initiatives from Jira: jiraErrorCount=0
2026-12-28 17:50:00.773  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 17:50:00.774  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Received Jira initiatives page: issues=1, total=1, jiraErrorCount=0
2026-12-28 17:50:00.794  INFO 1 --- [   scheduling-1] JiraNewInitiativeImportService$Companion : Finished importing new initiatives from Jira: received=1, existing=1, new=0, created=0, ignored=0, failed=0, jiraErrorCount=0
2026-12-28 17:50:00.882  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:50:01.004  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:50:04.536  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=5, total=31
2026-12-28 17:50:06.171  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=5, issues=5, total=31
2026-12-28 17:50:09.545  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=10, issues=5, total=31
2026-12-28 17:50:10.584  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=15, issues=5, total=31
2026-12-28 17:50:11.718  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=20, issues=5, total=31
2026-12-28 17:50:12.666  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=25, issues=5, total=31
2026-12-28 17:50:13.613  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=30, issues=1, total=31
2026-12-28 17:50:15.548  INFO 1 --- [   scheduling-1] aUpdatedTaskPersistenceService$Companion : Updated initiative status from Jira stages: agentId=2464, statusCode=targetSolution
2026-12-28 17:50:15.554  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=31, existing=31, skipped=0, archived=0, affectedAgents=1, jiraErrorCount=0
2026-12-28 17:50:15.554  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:50:16.113  INFO 1 --- [   scheduling-1] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 17:50:16.134  INFO 1 --- [   scheduling-1] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:50:16.135  INFO 1 --- [   scheduling-1] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0
2026-12-28 17:50:16.186  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Начата синхронизация Пульт → Jira, запуск=cron
2026-12-28 17:50:16.187  INFO 1 --- [   scheduling-1] r.s.p.s.a.AIAgentService$Companion       : Refresh 'inProgress' jira status for agents
2026-12-28 17:50:16.296  INFO 1 --- [   scheduling-1] r.s.p.sheduler.PultToJIraSyncScheduler   : Завершён запуск Пульт → Jira, запуск=cron, длительность=110 мс
2026-12-28 17:50:16.385  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': starting...
2026-12-28 17:50:24.595  INFO 1 --- [   scheduling-1] .OperationDetailsLoggingAspect$Companion : Scheduled process 'create metric applicability request': successfully processed
2026-12-28 17:50:54.165  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.u.t.JiraInitiativeUpdateManual : Started manual FromJiraUpdate scheduler execution
2026-12-28 17:50:54.166  INFO 1 --- [cTaskExecutor-2] .JiraUpdateOrchestratorService$Companion : Started FromJiraUpdate scheduler
2026-12-28 17:50:54.686  INFO 1 --- [cTaskExecutor-2] .JiraUpdateOrchestratorService$Companion : Started searching updated monitoring Tasks: updateDepth=3, maxResults=5
2026-12-28 17:50:55.779  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=5, total=31
2026-12-28 17:50:57.173  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=5, issues=5, total=31
2026-12-28 17:50:58.172  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=10, issues=5, total=31
2026-12-28 17:50:59.163  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=15, issues=5, total=31
2026-12-28 17:51:00.175  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=20, issues=5, total=31
2026-12-28 17:51:01.328  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=25, issues=5, total=31
2026-12-28 17:51:02.263  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=30, issues=1, total=31
2026-12-28 17:51:04.102  INFO 1 --- [cTaskExecutor-2] aUpdatedTaskPersistenceService$Companion : Updated initiative status from Jira stages: agentId=2464, statusCode=targetSolution
2026-12-28 17:51:04.108  INFO 1 --- [cTaskExecutor-2] .JiraUpdateOrchestratorService$Companion : Finished updated Task processing: received=31, existing=31, skipped=0, archived=0, affectedAgents=1, jiraErrorCount=0
2026-12-28 17:51:04.108  INFO 1 --- [cTaskExecutor-2] JiraUpdatedInitiativeProcessor$Companion : Started searching updated Jira initiatives: updateDepth=3, maxResults=5
2026-12-28 17:51:04.542  INFO 1 --- [cTaskExecutor-2] r.s.p.s.j.c.search.JiraSearchPaginator   : Jira Search page received successfully: startAt=0, issues=1, total=1
2026-12-28 17:51:04.555  INFO 1 --- [cTaskExecutor-2] JiraUpdatedInitiativeProcessor$Companion : Finished updating Jira initiatives: updated=0, archived=0
2026-12-28 17:51:04.556  INFO 1 --- [cTaskExecutor-2] .JiraUpdateOrchestratorService$Companion : Finished FromJiraUpdate scheduler: jiraErrorCount=0

```
