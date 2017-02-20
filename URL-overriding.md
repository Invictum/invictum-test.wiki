---
title: URL Overriding
---
#URL Overriding
Let's assume you have two environments for auto tests execution. Development is in the progress and each day you use another environment.

The first environment uses following URL - _http://env1.example.org_ and the second - _http://env2.example.org_. Let's assume there is a page with URL: _/pages/category/my-cool-page.html_ and tests open it directly via `open(...)` method.

In these case for the first env full URL looks like _http://env1.example.org/pages/category/my-cool-page.html_ and for the second env - _http://env2.example.org/pages/category/my-cool-page.html_.

For now it is not an issue, because you have _default_ URL key in MyCoolPage.yml (i. e. _default: /pages/category/my-cool-page.html_) and just change _webdriver.base.url_ option in accordance to environment.

Then you decided to test a modern URL cutter on env1 and URLs on it become shorter (e. g. _http://env1.example.org/category/my-cool-page.html_). And now there is an issue. Page URLs are different, but you still need to run tests on both environments. But to make it works you need use different URL keys based on environment. There is why URL overriding is designed.

##Multi-url page configuration
Set up several URLs for one page is quiet simple, just look to page YML example below:
```
name: My Cool Page
urls:
    default: /pages/category/my-cool-page.html
    short: /category/my-cool-page.html
...
```
As you can see _urls_ section contains two keys:
* _default_ - used by default mandatory key.
* _short_ - used for URL overriding.

Key name is not limited and depends on user needs. Each page could contain any number of unique URL keys.
URL Keys priority is following: _custom key_ -> _default_ -> _base site URL_ (from properties).

Sometimes base URL need to be different in a few tests, there is why base URL it also could be overrided for some tests. Look _serenity.properties_ example:
```
webdriver.base.url=http://env1.example.org
webdriver.base.url.ext=http://ext-env2.example.org
```

##Usage in jUnit style tests
To use URL overriding in jUnit tests just use _@Url_ annotation as in following code snippet:
```
@Test
public void myCoolTest() {
     myCoolPage.open(); //Browse to http://env1.example.org/pages/category/my-cool-page.html (default behaviour)
}
```

```
@Test
@Url("short")
public void myCoolTest() {
     myCoolPage.open(); //Browse to http://env1.example.org/category/my-cool-page.html (override URL - use short key)
}
```

```
@Test
@Url("ext:short")
public void myCoolTest() {
     myCoolPage.open(); //Browse to http://ext-env1.example.org/category/my-cool-page.html (override full URL)
}
```

##Usage in jBehave style tests
In jBehave style tests URL overriding is even simple - update scenario meta as in example below:
```
Scenario: Some scenario #1
Given ...
When ...
Then ...
<!-- Default behaviour browse to http://env1.example.org/pages/category/my-cool-page.html

Scenario: Some scenario #2
Meta: @url short
Given ...
When ...
Then ...
<!-- Browse to http://env1.example.org/category/my-cool-page.html

Scenario: Some scenario #3
Meta: @url ext:short
Given ...
When ...
Then ...
<!-- Browse to http://env1.example.org/pages/category/my-cool-page.html
```