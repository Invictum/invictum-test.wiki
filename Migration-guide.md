Migration guide from 0.1.15 to 1.x
====
### 1. Update maven dependencies.
```
<dependency>
    <groupId>com.github.invictum</groupId>
    <artifactId>invictum-test-core</artifactId>
    <version>1.1</version>
</dependency>
```
Note: _invictum-test-core_ is already included into _invictum-test-junit_ and _invictum-test-jbehave_.
### 2. Update properties.
```
invictum.pages.package.name=com.example.pages
invictum.panels.package.name=com.example.panels
...
```
Note: all invictum framework properties should be prefixed with _invictum_ keyword.
### 3. Update YAML files with locators extensions from .yaml to .yml
### 4. Set init strategy property
```
invictum.panel.init.strategy=com.github.invictum.panels.strategy.JqueryWaitStrategy
```
Note: default behaviour is changed, NoWaitStrategy is used by default.