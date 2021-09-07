## Introduction

As we move on to JakartaEE 10 the requirement for the standalone TCKs is to exist in its own spec/API repository. The specification project should own the TCK source and produce the TCK artifacts. 
[Here](https://docs.google.com/document/d/1yDXTUUULUrFrUi1DV_9OcBKIiZLVxrZkA38MMvYdP-U) is the detailed TCK proposal for JakartaEE 10.

The legacy standalone TCKs generated out of the JakartaEE TCK repo uses JavaTest harness and ANT to build and run the tests. 
The JAXRS TCK sources that exist in https://github.com/eclipse-ee4j/jakartaee-tck will be moved to https://github.com/eclipse-ee4j/jaxrs-api. The proof of concept PR https://github.com/eclipse-ee4j/jaxrs-api/pull/1002 can migrate around 400 tests using Arquillian framework, Junit5 and Maven. The TCK is built as a jar archive and is run against jersey implementation. The jaxrs-api/jaxrs-tck/ module builds the jakarta.ws.rs-tck-3.1-SNAPSHOT.jar. This jar is used by jaxrs-api/jersey-tck/ module to run the TCK tests.

## The POC PR https://github.com/eclipse-ee4j/jaxrs-api/pull/1002 :

 - Glassfish container is used to run the server tests against Jersey. The jersey jars within the downloaded glassfish bundle is replaced with the version of jersey that needs to be tested.
 - The required sources along with its dependent files were  moved from jakartaee-tck repo and they were modified to fix compilation errors and to execute the tests.

## Major files/folders mapping from jakartaee-tck to jaxrs-api:

### Test Sources

* jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/responsebuilder - > jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/api/rs/core/responsebuilder
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/responseclient - > jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/api/rs/core/responseclient 
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/uribuilder/ -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/api/rs/core/uribuilder
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/ee/rs/core/request/ -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/ee/rs/core/request
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/ee/rs/client/asyncinvoker/ -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/ee/rs/client/asyncinvoker

### Common files

* jakartaee-tck/src/com/sun/ts/tests/jaxrs/common -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/common
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/common/util -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/common/util
* jakartaee-tck/src/com/sun/ts/tests/common/webclient - > jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/common/webclient
* jakartaee-tck/src/com/sun/ts/tests/common/provider - > jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/common/provider
* jakartaee-tck/src/com/sun/ts/tests/common/impl - > jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/common/impl
* jakartaee-tck/src/com/sun/ts/lib/porting -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/lib/porting/
* jakartaee-tck/src/com/sun/ts/lib/util -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/lib/util
* jakartaee-tck/src/com/sun/ts/lib/implementation -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/lib/implementation/
* jakartaee-tck/src/com/sun/ts/lib/deliverable -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/lib/deliverable
* jakartaee-tck/src/com/sun/ts/tests/servlet/common/util/Data.java -> jaxrs-api/jaxrs-tck/src/main/java/jakarta/ws/rs/tck/lib/util/Data.java

In the above folders, only the java files required to build the test code were moved.

## Input parameters

The jaxrs-api/jersey-tck/pom.xml file provides the input values passed to the TCK jar jakarta.ws.rs-tck-3.1-SNAPSHOT.jar as system variables.
For eg:
`
<GLASSFISH_HOME>${project.build.directory}/glassfish6</GLASSFISH_HOME>
<servlet_adaptor>org.glassfish.jersey.servlet.ServletContainer</servlet_adaptor>
<webServerHost>localhost</webServerHost>
<webServerPort>8080</webServerPort>
<junit.log.traceflag>true</junit.log.traceflag>
<porting.ts.url.class.1>jakarta.ws.rs.tck.lib.implementation.sun.common.SunRIURL</porting.ts.url.class.1>
`

## Deployment Source

The file jaxrs-tck/src/main/java/jakarta/ws/rs/tck/ee/rs/core/request/JAXRSClientIT.java in the PR has the code for creating and deploying the archives to container using org.jboss.shrinkwrap.api.ShrinkWrap in createDeployment() method.

## Execute the test against Jersey 

The jaxrs-api/jersey-tck module is used to run the TCK using Jersey. The pom.xml is configured only for Jersey, using Glassfish 6.1 bundle to run the tests. Other implementations should have separate module to run the TCK.
Command to run the TCK from jersey-tck : `mvn clean verify -Parq-glassfish-managed`

## Pending tests to be migrated:

The PR migrated tests from below folders 
jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/responsebuilder (15)
jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/responseclient (85)
jakartaee-tck/src/com/sun/ts/tests/jaxrs/api/rs/core/uribuilder (128)
jakartaee-tck/src/com/sun/ts/tests/jaxrs/ee/rs/core/request (28)
jakartaee-tck/src/com/sun/ts/tests/jaxrs/ee/rs/client/asyncinvoker (147)

All the remaining tests in jakartaee-tck/src/com/sun/ts/tests/jaxrs & jakartaee-tck/src/com/sun/ts/tests/signaturetest/jaxrs need to be migrated except the below folders.  They are part of platform tests and should ideally remain within platform TCK bundle only.
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/jaxrs21/platform
* jakartaee-tck/src/com/sun/ts/tests/jaxrs/platform

## Other Pending Changes & Possible Improvements

1. There are sources that could be used across TCKs while separating them to respective repos. Those can be pulled as jars and used with a maven dependency. Reference [comment](https://github.com/eclipse-ee4j/jaxrs-api/pull/1002#discussion_r684979427). The jakartaee-tck project should  build those jars and push them to maven for use by moving TCK projects.

2. Create common deployment as mentioned by Ondre in slack channel https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1627033972014200?thread_ts=1624542758.005000&cid=C0131MLD538. The deployment code need not be repeated for other sets of server tests.
