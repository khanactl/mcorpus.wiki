The project's main dependencies.
* graphql-java 15.0 - [https://github.com/graphql-java/graphql-java](https://github.com/graphql-java/graphql-java)
* Ratpack 1.8.0 - [https://github.com/ratpack/ratpack](https://github.com/ratpack/ratpack)
* Netty 4.1.48.Final - [https://netty.io](https://netty.io)
* jooQ 3.14.1 - [https://www.jooq.org/](https://www.jooq.org/)
* nimbus-jose-jwt 9.12 - [https://connect2id.com/products/nimbus-jose-jwt](https://connect2id.com/products/nimbus-jose-jwt)

The project's complete list of dependencies:

```
com.tll:mcorpus-gql:jar:0.9.31-SNAPSHOT
+- com.tll:mcorpus-db:jar:1.4.21-SNAPSHOT:compile
+- org.postgresql:postgresql:jar:42.2.18:compile
   \- org.checkerframework:checker-qual:jar:3.5.0:compile
+- com.zaxxer:HikariCP:jar:3.4.5:compile
+- org.jooq:jooq:jar:3.14.1:compile
   \- org.reactivestreams:reactive-streams:jar:1.0.2:compile
+- javax.xml.bind:jaxb-api:jar:2.3.1:compile
   \- javax.activation:javax.activation-api:jar:1.2.0:compile
+- com.graphql-java:graphql-java:jar:15.0:compile
   +- org.antlr:antlr4-runtime:jar:4.7.2:compile
   \- com.graphql-java:java-dataloader:jar:2.2.3:compile
+- com.github.ben-manes.caffeine:caffeine:jar:2.8.6:compile
   \- com.google.errorprone:error_prone_annotations:jar:2.4.0:compile
+- com.google.guava:guava:jar:29.0-jre:compile
   +- com.google.guava:failureaccess:jar:1.0.1:compile
   +- com.google.guava:listenablefuture:jar:9999.0-empty-to-avoid-conflict-with-guava:compile
   +- com.google.code.findbugs:jsr305:jar:3.0.2:compile
   \- com.google.j2objc:j2objc-annotations:jar:1.3:compile
+- com.google.inject:guice:jar:4.2.3:compile
   +- javax.inject:javax.inject:jar:1:compile
   \- aopalliance:aopalliance:jar:1.0:compile
+- com.nimbusds:nimbus-jose-jwt:jar:9.1.2:compile
   \- com.github.stephenc.jcip:jcip-annotations:jar:1.0-1:compile
+- io.ratpack:ratpack-core:jar:1.8.0:compile
   +- io.netty:netty-codec-http:jar:4.1.48.Final:compile
      +- io.netty:netty-common:jar:4.1.48.Final:compile
      +- io.netty:netty-transport:jar:4.1.48.Final:compile
      \- io.netty:netty-codec:jar:4.1.48.Final:compile
   +- io.netty:netty-handler:jar:4.1.48.Final:compile
      \- io.netty:netty-resolver:jar:4.1.48.Final:compile
   +- io.netty:netty-handler-proxy:jar:4.1.48.Final:compile
      \- io.netty:netty-codec-socks:jar:4.1.48.Final:compile
   +- com.sun.activation:javax.activation:jar:1.2.0:compile
   +- org.javassist:javassist:jar:3.22.0-GA:compile
   +- com.fasterxml.jackson.core:jackson-databind:jar:2.11.3:compile
      +- com.fasterxml.jackson.core:jackson-annotations:jar:2.11.3:compile
      \- com.fasterxml.jackson.core:jackson-core:jar:2.11.3:compile
   +- com.fasterxml.jackson.dataformat:jackson-dataformat-yaml:jar:2.11.3:compile
   +- com.fasterxml.jackson.datatype:jackson-datatype-guava:jar:2.11.3:compile
   +- org.yaml:snakeyaml:jar:1.23:compile
   +- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:jar:2.11.3:compile
   \- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:jar:2.11.3:compile
+- io.ratpack:ratpack-exec:jar:1.8.0:compile
   +- io.ratpack:ratpack-base:jar:1.8.0:compile
   +- io.netty:netty-buffer:jar:4.1.48.Final:compile
   +- io.netty:netty-transport-native-epoll:jar:linux-x86_64:4.1.48.Final:compile
      \- io.netty:netty-transport-native-unix-common:jar:4.1.48.Final:compile
   \- io.netty:netty-tcnative:jar:linux-x86_64:2.0.30.Final:compile
+- io.ratpack:ratpack-guice:jar:1.8.0:compile
   \- com.google.inject.extensions:guice-multibindings:jar:4.1.0:compile
+- io.ratpack:ratpack-hikari:jar:1.8.0:compile
+- io.ratpack:ratpack-dropwizard-metrics:jar:1.8.0:compile
   +- io.dropwizard.metrics:metrics-core:jar:4.1.6:compile
   +- io.dropwizard.metrics:metrics-json:jar:4.1.6:compile
   +- io.dropwizard.metrics:metrics-healthchecks:jar:4.1.6:compile
   +- io.dropwizard.metrics:metrics-jvm:jar:4.1.6:compile
   +- io.dropwizard.metrics:metrics-annotation:jar:4.1.6:compile
   +- io.dropwizard.metrics:metrics-graphite:jar:4.1.6:compile
      \- com.rabbitmq:amqp-client:jar:5.5.3:compile
   +- io.dropwizard.metrics:metrics-jmx:jar:4.1.6:compile
   +- io.prometheus:simpleclient:jar:0.2.0:compile
   +- io.prometheus:simpleclient_common:jar:0.2.0:compile
   \- io.prometheus:simpleclient_dropwizard:jar:0.2.0:compile
+- org.slf4j:slf4j-api:jar:1.7.30:compile
+- org.apache.logging.log4j:log4j-api:jar:2.13.3:runtime
+- org.apache.logging.log4j:log4j-core:jar:2.13.3:runtime
+- org.apache.logging.log4j:log4j-slf4j-impl:jar:2.13.3:runtime
+- com.lmax:disruptor:jar:3.4.2:runtime
\- junit:junit:jar:4.13.1:test
   \- org.hamcrest:hamcrest-core:jar:1.3:test
```