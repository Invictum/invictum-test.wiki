---
title: Tricks
---
#Tricks
Trick is an isolated peace of functionality actually do not related to any context. Usually trick require access to WebDriver but it is not a rule.

##Using tricks
Tricks are accessible on _Page_ and _Panel_ levels. For example to init out of the box wait for Jquery trick use following code snippet:
```
...
public void clickAddToBasketButton() {
    locate("button").click();
    getTrick(Wait.class).waitForJquery();
}
...
```
As you can see it is really easy to init trick in any method inside _Pages_ and _Panels_.

There is a list of Tricks that present out of the box:
* _SafePicker_ allows to get WebElemnt's text gracefully.
* _Visibility_ allows to check WebElement's visibility with different conditions.
* _Wait_ waits for element presents with different conditions in more easy way.
* _WaitElement_ waits for element presents with different conditions in more easy way (adopted for WebElements).

##Trick example
Let's implement as example a simple trick. For example trick that allow to perform double, triple etc. click (yes it is not smart, but enough for test purposes).