I use GitHub packages for all my package distribution. This comes with a few nuances and complexities for those who want to develop using the API, but it is the cheapest option for me to host - *free*!

# Your pom.xml
First, add the dependency to your list of dependencies.
```xml
<dependency>
    <groupId>com.njdaeger</groupId>
    <artifactId>eds-api</artifactId>
    <version>2.0.0</version>
    <scope>provided</scope>
</dependency>
```
*Note: scope should be set to provided to ensure your plugin doesn't shade the API into your plugin.*

Next, we want to add the repository of this plugin to the list of repositories in your pom file. Your list of repositories should look similar to the following.
```xml
<repositories>
    <repository>
        <id>eds-api-github</id>
        <name>GitHub Packages</name>
        <url>https://maven.pkg.github.com/NJDaeger/EnhancedDebugStick-api</url>
    </repository>
</repositories>
```

# Authenticating
GitHub packages has the small caveat of not being publicly accessible via the maven pipeline, it requires you are logged into your GitHub account to access the packages. This is a relatively simple process, it just involves modifying your local .m2 settings file. This file is usually located at `C:\Users\<your_user>\.m2\settings.xml`. 

Open that settings file, and if you don't already have a `servers` section, we can add one. In this servers section, we are going to add our login information for GitHub. It should look like the following:

```xml
<servers>
    <server>
        <id>github</id>
        <username>YOUR_USERNAME</username>
        <password>YOUR_AUTH_TOKEN</password>
    </server>
</servers>
```
* Replace `YOUR_USERNAME` with your GitHub username
* Replace `YOUR_AUTH_TOKEN` with a generated GitHub personal access token.
  * Generate this by going to your GitHub settings > Developer Settings > Generate new token
  * This token you generate should have the `read:packages` scope to behave correctly.

That should be it! Save the file and reload your maven project.

