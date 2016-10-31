## Content
1. [JUnit module](https://github.com/Invictum/invictum-test/wiki/_new#junit-module)
2. [JBehave module](https://github.com/Invictum/invictum-test/wiki/_new#jbehave-module)
3. Hybris module
4. Allure module

***

## JUnit module

### Description
Module which one provides possibility to execute JUnit test.
### Maven dependency
```
<dependency>
    <groupId>com.github.invictum</groupId>
    <artifactId>invictum-test-junit</artifactId>
    <version>${invictum.version}</version>
</dependency>
```
where `${invictum.version}` - required version
### Using
For example, let's try to create some REST api test:
* After dependencies are added to your project you can create class with a test.
* Mark your class with tag `@RunWith(EnhancedSerenityRunner.class)`.
* Make sure that you imported "com.github.invictum.EnhancedSerenityRunner" if you would like to use the latest features of our framework. 
```
@RunWith(EnhancedSerenityRunner.class)
@WithTagValuesOf("area:api")
public class DateApiTest {

    private static RequestSpecification requestSpecification = null;

    @BeforeClass
    public static void makeDateRequest() {
        requestSpecification = SerenityRest.rest().baseUri("http://date.jsontest.com");
    }

    @Test
    public void validateDateResponseCode() {
        requestSpecification.get();
        SerenityRest.then().statusCode(200);
    }
}
```

***

## JBehave module

### Description
Module which one provides possibility to execute JBehave test.
### Maven dependency
```
<dependency>
    <groupId>com.github.invictum</groupId>
    <artifactId>invictum-test-jbehave</artifactId>
    <version>${invictum.version}</version>
</dependency>
```
where `${invictum.version}` - required version
### Using:
* At first, create .story file with step-by-step test implementation:
```
Scenario: Perform search on wiki
Meta: @setCookieExample myCookie
Given user is on 'Main' page
When search for 'xml'
Then 'XML' title is present in search results
```
* Implement class with definitions for each step, for example:
```
    @Steps
    SearchSteps searchSteps;

    @When("search for '$search'")
    public void performSearchFor(@Named("$search") String searchCriteria) {
        searchSteps.fillSearchForm(searchCriteria);
        searchSteps.performSearch();
    }
```
* Then you could implement class with step implementation:
```
    @Step
    public void fillSearchForm(String searchCriteria) {
        mainPage.getPanel(SearchPanel.class).fillSearchCriteria(searchCriteria);
    }
```