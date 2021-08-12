# Development
**DRAFT**

This page summarizes the development setup and the release process for the semver-library.

## Gradle 
semver-library is built using Gradle. For convenience a **release** task is provided that stream lines the release process up to Maven Central. 
### Sequence Diagram Of "release" Task
![release sequence diagram](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/musk/semver-tool/main/diagrams/build.puml)
### Properties For Controling the Release