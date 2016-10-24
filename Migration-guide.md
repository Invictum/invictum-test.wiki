Use following steps to migration:
1. Update maven dependencies.
```
<dependency>
    <groupId>com.github.invictum</groupId>
    <artifactId>invictum-test-core</artifactId>
    <version>1.1</version>
</dependency>
```
Note: invictum-test-core is already included into invictum-test-junit and invictum-test-jbehave.
2. Update properties.
```
invictum.pages.package.name=com.nbty.hb.pages
invictum.panels.package.name=com.nbty.hb.panels
...
```
Note: all invictum framework properties should be prefixed with invictum.
3. Update YAML files with locators extensions from .yaml to .yml