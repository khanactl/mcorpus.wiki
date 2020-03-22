The project's main dependencies.
* graphql-java 14.0 - [https://github.com/graphql-java/graphql-java](https://github.com/graphql-java/graphql-java)
* Ratpack 1.7.6 - [https://github.com/ratpack/ratpack](https://github.com/ratpack/ratpack)
* Netty 4.1.37.Final - [https://netty.io](https://netty.io)
* JooQ 3.13.1 - [https://www.jooq.org/](https://www.jooq.org/)
* nimbus-jose-jwt 8.10 - [https://connect2id.com/products/nimbus-jose-jwt](https://connect2id.com/products/nimbus-jose-jwt)

The project's complete list of dependencies:
`
com.tll:mcorpus-gql:jar:0.9.27-SNAPSHOT
+- com.tll:mcorpus-db:jar:1.4.11:compile
+- org.postgresql:postgresql:jar:42.2.11:compile
+- com.zaxxer:HikariCP:jar:3.4.2:compile
+- org.jooq:jooq:jar:3.13.1:compile
   \- org.reactivestreams:reactive-streams:jar:1.0.2:compile
+- javax.xml.bind:jaxb-api:jar:2.3.1:compile
   \- javax.activation:javax.activation-api:jar:1.2.0:compile
+- com.graphql-java:graphql-java:jar:14.0:compile
   +- org.antlr:antlr4-runtime:jar:4.7.2:compile
   \- com.graphql-java:java-dataloader:jar:2.2.3:compile
+- com.github.ben-manes.caffeine:caffeine:jar:2.8.1:compile
   +- org.checkerframework:checker-qual:jar:3.1.0:compile
   \- com.google.errorprone:error_prone_annotations:jar:2.3.4:compile
+- com.google.guava:guava:jar:28.2-jre:compile
   +- com.google.guava:failureaccess:jar:1.0.1:compile
   +- com.google.guava:listenablefuture:jar:9999.0-empty-to-avoid-conflict-with-guava:compile
   +- com.google.code.findbugs:jsr305:jar:3.0.2:compile
   \- com.google.j2objc:j2objc-annotations:jar:1.3:compile
+- com.google.inject:guice:jar:4.2.3:compile
   +- javax.inject:javax.inject:jar:1:compile
   \- aopalliance:aopalliance:jar:1.0:compile
+- com.nimbusds:nimbus-jose-jwt:jar:8.10:compile
   +- com.github.stephenc.jcip:jcip-annotations:jar:1.0-1:compile
   \- net.minidev:json-smart:jar:2.3:compile (version selected from constraint [1.3.1,2.3])
      \- net.minidev:accessors-smart:jar:1.2:compile
         \- org.ow2.asm:asm:jar:5.0.4:compile
+- io.ratpack:ratpack-core:jar:1.7.6:compile
   +- io.netty:netty-codec-http:jar:4.1.37.Final:compile
      +- io.netty:netty-common:jar:4.1.37.Final:compile
      +- io.netty:netty-transport:jar:4.1.37.Final:compile
         \- io.netty:netty-resolver:jar:4.1.37.Final:compile
      \- io.netty:netty-codec:jar:4.1.37.Final:compile
   +- io.netty:netty-handler:jar:4.1.37.Final:compile
   +- com.sun.activation:javax.activation:jar:1.2.0:compile
   +- org.javassist:javassist:jar:3.22.0-GA:compile
   +- com.fasterxml.jackson.core:jackson-databind:jar:2.10.3:compile
      +- com.fasterxml.jackson.core:jackson-annotations:jar:2.10.3:compile
      \- com.fasterxml.jackson.core:jackson-core:jar:2.10.3:compile
   +- com.fasterxml.jackson.dataformat:jackson-dataformat-yaml:jar:2.10.3:compile
   +- com.fasterxml.jackson.datatype:jackson-datatype-guava:jar:2.10.3:compile
   +- org.yaml:snakeyaml:jar:1.23:compile
   +- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:jar:2.10.3:compile
   \- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:jar:2.10.3:compile
+- io.ratpack:ratpack-exec:jar:1.7.6:compile
   +- io.ratpack:ratpack-base:jar:1.7.6:compile
   +- io.netty:netty-buffer:jar:4.1.37.Final:compile
   +- io.netty:netty-transport-native-epoll:jar:linux-x86_64:4.1.37.Final:compile
      \- io.netty:netty-transport-native-unix-common:jar:4.1.37.Final:compile
   \- io.netty:netty-tcnative:jar:linux-x86_64:2.0.30.Final:compile
+- io.ratpack:ratpack-guice:jar:1.7.6:compile
   \- com.google.inject.extensions:guice-multibindings:jar:4.1.0:compile
+- io.ratpack:ratpack-hikari:jar:1.7.6:compile
+- io.ratpack:ratpack-dropwizard-metrics:jar:1.7.6:compile
   +- io.dropwizard.metrics:metrics-core:jar:4.1.5:compile
   +- io.dropwizard.metrics:metrics-json:jar:4.1.5:compile
   +- io.dropwizard.metrics:metrics-healthchecks:jar:4.1.5:compile
   +- io.dropwizard.metrics:metrics-jvm:jar:4.1.5:compile
   +- io.dropwizard.metrics:metrics-annotation:jar:4.1.5:compile
   +- io.dropwizard.metrics:metrics-graphite:jar:4.1.5:compile
      \- com.rabbitmq:amqp-client:jar:5.5.3:compile
   +- io.dropwizard.metrics:metrics-jmx:jar:4.1.5:compile
   +- io.prometheus:simpleclient:jar:0.2.0:compile
   +- io.prometheus:simpleclient_common:jar:0.2.0:compile
   \- io.prometheus:simpleclient_dropwizard:jar:0.2.0:compile
+- org.slf4j:slf4j-api:jar:1.7.30:compile
+- org.apache.logging.log4j:log4j-api:jar:2.13.1:runtime
+- org.apache.logging.log4j:log4j-core:jar:2.13.1:runtime
+- org.apache.logging.log4j:log4j-slf4j-impl:jar:2.13.1:runtime
+- com.lmax:disruptor:jar:3.4.2:runtime
\- junit:junit:jar:4.12:test
   \- org.hamcrest:hamcrest-core:jar:1.3:test
`