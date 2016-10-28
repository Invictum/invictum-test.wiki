* `invictum.locators.directory` - directory with all locators, default value: "locators";
* `invictum.default.url.key` - key from yml file to extract default page url, default value: "default";
* `invictum.rest.schemas.directory` - directory with rest schemas for validation, default value: "rest/schemas";
* `invictum.pages.package.name` - package with pages implementation, will scan all project for default;
* `invictum.panels.package.name` - package with panel implementation, will scan all project for default;
* `invictum.fixtures.package.name` - package with fixtures implementation, will scan all project for default;
* `invictum.full.dto.view` - ?, default value: "false";
* `invictum.data.provider.parser` - data provider to extract locators from file, you can create your implementation for custom files, default provider: .yml;
* `invictum.panel.init.strategy` - strategy for initialising panels, available options:
 * "com.github.invictum.panels.strategy.NoWaitStrategy" - default value; 
 * "com.github.invictum.panels.strategy.JqueryWaitStrategy";