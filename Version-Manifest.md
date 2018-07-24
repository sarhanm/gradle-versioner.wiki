# Version Manifest

Most companies keep a manifest of all the dependencies in use and the versions of those dependencies. This feature is very similar to maven's BOM files with dependencyManagement section.

## Defining the Version Manifest

To define which version manifest to use, you simply add a dependency to the `versionManifest` configuration. 

### Version Manifest via Maven BOM

```
# build.gradle
apply plugin: 'com.sarhanm.version-resolver'

dependencies{
    versionManifest "group:artifactId:version:classifier@pom"
}
```

BOM files MUST have a `.pom` extension.

### Version Manifest via YAML file

You can define a YAML file that contains all the dependencies and their versions. The yaml file MUST contain

1. A version of the yaml (this is used for backward compatibility)
1. A 'modules' map that define your dependencies

Example:
```
# versions.yaml
version: 1.0
modules:
  'com.mycompany:auth-service-api': 1.3.4.master.abfd34
  'commons-lang:commons-lang': 1.3.5
```

Example of specifying a YAML file as the version manifest.
```
# build.gradle
apply plugin: 'com.sarhanm.version-resolver'

dependencies{
    versionManifest "group:artifactId:version:classifier@yaml"
}
```

The `@yaml` extension is used here, but you can have any file extension as long as the file contents are YAML.

## Defining Version Manifest for Buildscript Dependencies

You can also use this resolve versions of dependencies in your buildscript.

```
import com.sarhanm.resolver.VersionResolutionConfigurer
buildscript{ scriptHandler ->

    VersionResolutionConfigurer.configureVersionResolution(project, 
            null, //the options, can you pass in an options object if you need to.
            scriptHandler.configurations, 
            scriptHandler.repositories)
    
        dependencies {
            versionManifest 'com.mycompany:release-platform:version@pom"

            //use version manifest to resolve auto
            classpath 'commons-lang:commons-lang:auto"
        }
    }
}
```

## Manually defining URL of version manifest

This is NOT a recommended method but for those who do not publish their BOM or YAML to a maven/ivy repository, you can manually point to the version manifest file.

You can specify a url and an optional username and password.

```
# build.gradle
apply plugin: 'com.sarhanm.version-resolver'
    
versionResolver{
    versionManifest{
        url 'https://my-url.com/versions.yaml'
        username 'myusername'
        password 'mypassword'
        ignoressl true
    }
}
```

Look at [VersionManifestOption](../src/main/groovy/com/sarhanm/resolver/VersionResolverOptions.groovy) for all available configurable options. 