# Ruby Capybara E2E Test Examples

A collection of browser-testing exercises, including Ruby projects using Cucumber, Capybara, and Selenium.

## Projects

- `cucumber/enjoeat` contains Cucumber scenarios for restaurant browsing, cart, and order flows.
- Other folders contain separate practice projects; check each project for its own dependencies and configuration.

## Run the EnjoEat suite

Requirements: Ruby, Bundler, Chrome, and a compatible WebDriver. The application under test must be available at `http://localhost:3000`.

```bash
cd cucumber/enjoeat
bundle install
BROWSER=chrome bundle exec cucumber
```
