# Version Resolver Plugin

The version resolver plugin allows you to set dynamic versions or version ranges on dependencies that are versioned with the [[versioner|Versioner]] plugin

## Why us this plugin's version resolution?

There are other plugins that resolve versions from a version manifest file (BOM or otherwise). The reason you would use this plugin's `com.sarhanm.version-resolver` is to use dynamic versions and version ranges that understand the version schema and enforce versions coming from a manifest. 

## Version Resolution

Applying the `com.sarhanm.version-resolver` will add a resolution strategy to resolve all versions (transitive and direct) from the version manifest you define. 

### AUTO versions

If the version of the dependency is marked as `auto` (recommended), then an error is thrown if a version is not found in the version manifest. Otherwise, it assumes that resolving that version is not required and will be completed by another resolution strategy.

```
    // build.gradle
    apply plugin: 'com.sarhanm.version-resolver'
    
    versionManifest 'com.mycompany:release-platform:version@pom"
    
    dependencies{
        //version must come from version manifest
        compile 'com.mycompany:auth-service-api:auto'
        
        //Will try to resolve from version manifest, 
        //but will not fail if no version is defined
        compile 'commons-lang:commons-lang'
    }
```

### Overriding versions

Any version directly specified in the dependencies section of the `build.gradle` file will override versions coming from the manifest.

```
    // build.gradle
    apply plugin: 'com.sarhanm.version-resolver'
    
    
    
    dependencies{

        versionManifest 'com.mycompany:release-platform:version@pom"

        //Coming from version manifest
        compile 'com.mycompany:auth-service-api:auto'

        //irregardless of the version is in the manifest, use this version instead
        compile 'commons-lang:commons-lang:1.2.4'
    }
```

### Dynamic Versions

All versions (dynamic or otherwise) can be defined in the version manifest or explicitly added to the dependency. For the examples below, we add them to the dependencies directly to simplify the examples.

Example:

```
apply plugin: 'com.sarhanm.version-resolver'
    
dependencies{
    compile 'com.sarhanm:my-project:1.2.master+
    compile 'com.sarhanm:my-other-proj:[1.2.3.feature-fixing-something,)
    compile 'com.sarhanm:another-proj:(1.2.3.master,1.3.0.master)
}
```

Each dynamic version or range is bound to a branch and cannot span branches, since there is no inherit ordering among branches.
 
Version ranges are your typical ranges. `[` and `]` mean inclusive and `(` and `)` mean exclusive. 

Here are more examples to help explain how dynamic versions work

```
    # build.gradle
        
    apply plugin: 'com.sarhanm.version-resolver'
    
    
    dependencies{
        //highest version greater than 1.2.3 from the master branch
        compile 'com.sarhanm:my-project:1.2.3.master+

        //highest version greater than 1.2 from the master branch
        compile 'com.sarhanm:my-project-a:1.2.n.master+
        
        //highest version greater than 1 from the master branch
        compile 'com.sarhanm:my-project-b:1.n.n.master+

        //highest version greater than 1.3.2 from the hotfix-fixing-issue branch
        compile 'com.sarhanm:my-project-c:1.3.2.n.hotfix-fixing-issue+

        //highest version greater than 1.3 from the feature-my-fix branch
        compile 'com.sarhanm:my-project-d:1.3.n.feature-my-fix+
    }  
```
Dynamic versions require at least the first three digits or `n` (which means any value) and the branch. 


You can review the [unit test](https://github.com/sarhanm/gradle-versioner/tree/master/src/test/groovy/com/sarhanm/resolver/VersionDynamicTest.groovy) to get a better idea of what constitutes a valid dynamic version