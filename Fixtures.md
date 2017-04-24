---
title: Fixtures
---
# Fixtures
Fixture is a condition that should be applied to the system before test and optionally reverted after test. Let's imagine there is an auto test covers following scenario: work with my account for some customer. In case of regular approach UI test should register a new customer and then do some stuff related to account management. But in this case specified auto test become more fragile, if registration fail account management logic become undefined. Actually there is no significant difference between a way of how to register customer, because main goal of auto test is to verify account management. So ability to create customer in non regular and fast way is an excellent candidate for fixture (e. g. registration via REST API or even record creation directly in database).

## Using fixtures in jUnit
Using fixtures is a quite simple, just annotate test method with _@Fixture_ and specify fixture class:
```
...
@Test
@Fixture(MyFixture.class)
public void someTest() {
    ...
}
...
```

It is possible to pass string parameters to fixture:
```
...
@Test
@Fixture(value = MyFixture.class, parameters = {"param1", "param2"})
public void someTest() {
    ...
}
...
```

Passing a bunch of Fixtures is achievable with _@Fixtures_ annotation that combine several fixtures:
```
...
@Test
@Fixtures(
            @Fixture(value = MyFixture.class),
            @Fixture(value = MyAnotherFixture.class, parameters = {"param1", "param2"})
    )
public void someTest() {
    ...
}
...
```

## Using fixtures in jBehave
Using fixtures in jBehave style test is even more simple. Just specify fixture class name in meta of scenario:
```
...
Scenario: My cool scenario
Meta: @MyFixture param1, param2
Given ...
When ...
Then ...
...
```

## Fixture creation example
Let's implement a fixture that creates customer record with given email in database before test and remove it before test.

```
public class RegisterCustomer extends AbstractFixture {

    int id;
    
    @Override
    public void prepareCondition() {
        String email = getParam(0);
        id = DbUtil.createCustomer(email);
    }

    @Override
    public void rollbackCondition() {
        DbUtil.removeCustomerById(id);
    }
}
```

Little clarifications:
* All fixtures should extend _AbstractFixture_ class.
* Parameters passed to fixture could be accessible via `getParam(n)` method. If inexistent param index will be specified, null value will be returned.
* `rollbackCondition()` method is actually optional and applicable only for fixtures that require revert something.