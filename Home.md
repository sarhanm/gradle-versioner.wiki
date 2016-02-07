# Gradle Versioner Plugin

[![Build Status](https://travis-ci.org/sarhanm/gradle-versioner.svg?branch=master)](https://travis-ci.org/sarhanm/gradle-versioner)

With this plugin, you can create project versions like: ```2.1.6.master.d9741b1```

The values in the version string are derived from the state of the git repository.

This allows you to:

1. Not worry about what the project version should be
1. Project version is set based on your branch name so
    1. Alleviates issues of updating the version before you push.
    1. You know where a version of a library came from
1. The commit hash is part of the version string so hotfixing is based off the correct commit hash, not from a branch you think is probably the right place to fork. 

## The Plugins

There are two plugins that can be applied to your project.  

### [[com.sarhanm.versioner|Versioner]]
### [[com.sarhanm.version-resolver||Version Resolver]]


## Compatability

| Gradle Version | Compatible Versioner Version |
|----------------|:----------------------------:|
| < 2.2.1        | 1.0.58.master.5666bb7        |
| 2.2.1 - 2.3    | 2.0+                         |
| >= 2.4         | 2.1+                         |


## How to Install

https://plugins.gradle.org/plugin/com.sarhanm.versioner
