# Grails User

Download the jar file of Gmock from the download list, and drop it in the lib directory of your grails project. That's it. Then you can start writing your unit tests with Gmock.

Since Grails 1.2, a [dependency resolution](http://grails.org/doc/latest/guide/single.html#3.7%20Dependency%20Resolution) mechanism is introduced. You can simply specify the dependency of Gmock in the grails-app/conf/BuildConfig.groovy file of your grails project as below:

```java
grails.project.dependency.resolution = {
    ...
    repositories {        
        grailsPlugins()
        grailsHome()
        mavenCentral() // Gmock is in the Maven Central Repository
    }
    dependencies {
        test 'org.gmock:gmock:0.8.0'
        test 'org.hamcrest:hamcrest-library:1.1' // Optionally, you can use hamcrest matchers
        ...
    }
}
```

# Maven User
```xml
<build>
    <plugins>
        <!-- the gmaven plugin is needed to compile the tests which have to be written in Groovy -->
        <plugin>
            <groupId>org.codehaus.groovy.maven</groupId>
            <artifactId>gmaven-plugin</artifactId>
            <version>1.0-rc-5</version>
            <executions>
                <execution>
                    <goals>
                        <goal>testCompile</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>

<dependencies>
    <!-- Gmock 0.8.0 needs Groovy 1.6.x where x >= 1 -->
    <dependency>
        <groupId>org.codehaus.groovy</groupId>
        <artifactId>groovy-all</artifactId>
        <version>1.6.1</version>
    </dependency>
    <!-- you can use junit or testng -->
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.5</version>
        <scope>test</scope>
    </dependency>
    <!-- Gmock 0.8.0 -->
    <dependency>
        <groupId>org.gmock</groupId>
        <artifactId>gmock</artifactId>
        <version>0.8.0</version>
        <scope>test</scope>
    </dependency>
    <!-- optionally, you can use hamcrest matchers -->
    <dependency>
        <groupId>org.hamcrest</groupId>
        <artifactId>hamcrest-library</artifactId>
        <version>1.1</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

# @Grab User

There is a classloader issue when using Gmock with `@Grab`. So the following script will fail with a `CodeGenerationException` caused by `ClassNotFoundException` of `org.gmock.internal.cglib.proxy.Factory`:

```java
@Grab('org.gmock:gmock:0.8.0')
import org.gmock.GMockTestCase

class GMockWithGrabTest extends GMockTestCase {
    void testMock() {
        def m = mock() // throws a CodeGenerationException
        m.fun()
        play {
            m.fun()
        }
    }
}
```

We have to config grape to use system class loader as below:

```java
@Grab('org.gmock:gmock:0.8.0')
@GrabConfig(systemClassLoader = true)
import org.gmock.GMockTestCase

class GMockWithGrabTest extends GMockTestCase {
    void testMock() {
        def m = mock() // mocks successfully
        m.fun()
        play {
            m.fun()
        }
    }
}
```