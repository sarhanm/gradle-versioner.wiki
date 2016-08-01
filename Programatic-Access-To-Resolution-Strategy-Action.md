You can retrieve the version resolver action to apply to other third party libraries. 

For example, if you are using spring's Dependency Management Plugin, you can add the resolver to their resolution strategy

```
def resolverAction = project.findProperty('versionResolverAction')
dependencyManagement {
        overriddenByDependencies = false
        resolutionStrategy { ResolutionStrategy s ->
            s.eachDependency(resolverAction)
        }
    }
```

Currently, this would only be helpful if you want to use their exclusion strategy. You cannot use their BOM resolution due to https://github.com/spring-gradle-plugins/dependency-management-plugin/issues/102
