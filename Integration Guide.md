# Integration

The Gini SDK is distributed via a JAR file that you can [download from the Gini website](https://www.gini.net/partner/downloads/).
In the future, we may upload the Gini SDK on Maven Central for a more convenient integration.

At the moment, simply add the jar to your application's libraries and also add the needed dependencies. We recommend
using [Android Studio with Gradle](https://developer.android.com/tools/studio/index.html), which
is the official IDE for Android development. By default, projects created with Android Studio have a `libs` directory
and Android Studio's project scaffold also adds the following lines to the `build.gradle` Gradle script:

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
}
```

These lines automatically add all jars in the `libs` directory as dependency. Therefore, if you drop the `GiniSDK.jar`
file into this `libs` directory, the Gini SDK is added automatically, although you have to add the dependencies manually
(see below).

## Dependencies

The Gini Android SDK only has three small dependencies:

* [Volley from Google](http://developer.android.com/training/volley/index.html)([AOSP Repository](https://android.googlesource.com/platform/frameworks/volley))
* [Bolts from facebook](https://github.com/BoltsFramework/Bolts-Android)
* IntelliJ Annotations

All dependencies are available on Maven central. Because of that, it is very easy to integrate them with your familiar
tooling.

### Gradle
```
dependencies {
    compile 'com.mcxiaoke.volley:library:1.0.0'
    compile 'com.parse.bolts:bolts-android:1.1.3'
    compile 'org.jetbrains:annotations:13.0'
}
```

### Maven

```
<dependency>
	<groupId>com.mcxiaoke.volley</groupId>
	<artifactId>library</artifactId>
	<version>1.0.0</version>
</dependency>
<dependency>
	<groupId>com.parse.bolts</groupId>
	<artifactId>bolts-android</artifactId>
	<version>1.1.3</version>
</dependency>
<dependency>
	<groupId>com.intellij</groupId>
	<artifactId>annotations</artifactId>
	<version>12.0</version>
</dependency>
```

## Integrating the Gini SDK


The Gini SDK provides the `Gini` class which is a façade to all functionality of the Gini SDK. We recommend using an
instance of this class singleton-like. By saying singleton-like we mean that you somehow manage to create and keep
one instance at application start. Instead of creating a new instance every time when you need to interact with the
Gini API, you reuse this instance. This has the benefits that the SDK can reuse sessions between requests to the
Gini API which may save a noteworthy number of HTTP requests.

### Creating the Gini SDK instance

In order to create an instance of the `Gini` class, you need both your client id and your client secret. If you don't
have a client id and client secret yet, you need to register your application with Gini. [See the Gini API documentation
to find out how to register your Application with Gini](http://developer.gini.net/gini-api/html/guides/oauth2.html#first-of-all-register-your-application-with-gini).

All requests to the Gini API are made on behalf of a user. This means particularly that all created documents are bound
to a specific user account. But since you are most likely only interested in the results of the semantic document
analysis and not in a cloud document storage system, the Gini API has the feature of "anonymous users". This means that
user accounts are created on the fly and the user account is unknown to your application's user.

The following example describes how to use the Gini API in your application with such anonymous user accounts. To use
the Gini API, you must create an instance of the `Gini` class. The `Gini` instance is configured and created with the
help of the `SdkBuilder` class. In this example, the anonymous users are created with the email domain "@example.com".
An example of a username created with this configuration would be `550e8400-e29b-11d4-a716-446655440000@example.com`

```
import net.gini.android.SdkBuilder;
import net.gini.android.DocumentTaskManager;

...

// The Gini instance is a façade to all available managers of the Gini SDK. Configure and create the SDK with
// the SdkBuilder.
Gini gini = new SdkBuilder(getContext(), "gini-client-id", "GiniClientSecret", "@example.com").build();
// The DocumentTaskManager provides the high-level API to work with documents.
DocumentTaskManager documentManager = gini.getDocumentTaskManager();
```

Congratulations, you successfully integrated the Gini SDK. [[Read on to find out how to do common tasks with the Gini SDK.|Common\ Tasks]]
