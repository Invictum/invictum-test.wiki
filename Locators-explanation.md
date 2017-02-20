---
title: Locators explanation
---
#Locators explanation

##Locator types
As mentioned locators specified in separate YML file. Let's look at _locators_ section in _BasketPage.yml_:
```
name: Basket Page
urls:
    default: /basket.html
locators:
    empty.section: "//section[contains(@class, 'basket-empty')]"
    checkout.button: "button.checkout"
```
In example above two elements locators are described: _empty.section_, _checkout.button_. As you mention the firs locator is xpath selector and the second is css selector. So these two types of selectors are detected automatically and there is no need to explicitly specify their type.

It is possible to specify locator type explicitly, for now only one additional type is supported - jQuery selector:
```
some.element: "jquery = .leaflet-control-container:visible"
```
Described example is an equivalent of _$('.leaflet-control-container:visible')_ command in browser console. jQuery selectors allow to handle modern UI with a lot of the same element that differs only by CSS attribute.

Mind that jQuery lib will be injected into page even if not present on Page by default (thanks God to Serenity).

##Locator parametrization
Sometimes it is necessary to parametrize locator with some value from code. For example you have Add to Cart button on Product page and its id changes based on product number.
In these case you may use template locator:
```
some.element: "button#sku-{1}"
another.element: "button#sku-{2}-{1}"
```
Where _{1}_ is an template part, it will be replaced with real value. To do it use following code snippet:
```
locate("some.element", "42"); //CSS selector: button#sku-42
locate("another.element", "42", "22"); //CSS selector: button#sku-22-42
```
You may specify any number of parameters in template, just don't forget to parametrize them in `locate(...)` method. Specified logic applicable for both _Pages_ and _Panels_.