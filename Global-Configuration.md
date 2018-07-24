# Global Configuration

## Versioner Setup
Because of [#-1322](https://github.com/gradle/gradle/issues/1322) you cannot apply this plugin in any initializing scripts (scripts found in init.d) directly.

This is a common case for most companies and the way to get around this issue is to create a plugin that is applied on a Gradle object and setup your global configuration in that plugin.

Example:

```

initscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.mycompany.gradle:gradle-init-plugins:1.0.41.master.7fd157c'
    }
}

plugins.apply com.mycompany.init.InitSetupPlugin
```

where `com.mycompany.gradle:gradle-init-plugins` jar contains:

```
class InitSetupPlugin implements Plugin<Gradle> {

    void apply(Gradle gradle) {
        gradle.allprojects(new ClosureBackedAction<Project>({ Project project ->
            
            project.plugins.apply VersionerPlugin
            //Add versioner options/configuration
        }
    }
```

## Global Version Resolution Setup

Version resolution can be applied to the project dependencies and to buildscript dependencies. The version manifest used for each dependency set can be the same or different manifests.

### Global buildscript Dependencies

```
class InitSetupPlugin implements Plugin<Gradle> {

    void apply(Gradle gradle) {
        
        gradle.allprojects(new ClosureBackedAction<Project>({ Project project ->

            VersionResolutionConfigurer.configureVersionResolution(project, 
                null, //the options, can you pass in an options object if you need to.
                project.buildscript.configurations, 
                project.buildscript.repositories)

             project.buildscript { ScriptHandler handler ->
                handler.dependencies {
                    versionManifest 'com.mycompany:release-platform:version@pom"
                }
            }
        }))
    }
}
```