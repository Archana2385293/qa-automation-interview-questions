# 4. Pytest, BDD and Framework Design (Questions 56-70)

**56. Why Pytest over unittest?**
Plain assert statements, powerful fixtures, parametrization, markers, a rich plugin ecosystem (html reports, xdist, rerunfailures) and less boilerplate.

**57. What is a fixture?**
A reusable function that provides setup (and teardown after yield) to tests. Tests ask for it by name as an argument. Scopes are function, class, module and session.

**58. What is conftest.py?**
A special file where shared fixtures and hooks live. Pytest finds it automatically, so tests do not need to import fixtures.

**59. What is parametrization?**
Running one test with many data sets using @pytest.mark.parametrize. It gives data-driven testing without copy-pasted tests, and each data set is reported as its own test.

**60. What are markers and how do you use them?**
Labels such as smoke, regression and negative added with @pytest.mark.name. Run a group with pytest -m smoke. Register them in pytest.ini to avoid warnings.

**61. How do you run only failed tests or skip tests?**
pytest --lf runs last failed tests. Use @pytest.mark.skip, skipif or xfail for known issues.

**62. How do you handle flaky tests?**
Find the root cause first (timing, shared data, environment). Replace sleeps with proper waits, make tests independent, and use a limited retry (pytest-rerunfailures) only as a safety net, never as the fix.

**63. What is BDD and what is Gherkin?**
Behaviour-Driven Development describes behaviour in plain language that business, developers and testers share. Gherkin is the syntax: Feature, Scenario, Given (context), When (action) and Then (outcome).

**64. What is the difference between Scenario and Scenario Outline?**
A Scenario runs once. A Scenario Outline runs once for every row in an Examples table, replacing placeholders in angle brackets. It is BDD's way of doing data-driven tests.

**65. How are step definitions connected to feature files?**
Each Gherkin step is matched by text (or pattern) to a Python function decorated with given, when or then. In pytest-bdd, scenarios("file.feature") loads the feature, and in Cucumber the glue code does the same.

**66. What is the difference between Cucumber and pytest-bdd?**
Cucumber is the original tool (Java, JavaScript and others). pytest-bdd is the Python version built on Pytest, so fixtures, markers and plugins work with BDD scenarios. Behave is another Python BDD tool with its own runner.

**67. What are hooks in BDD?**
Code that runs before or after scenarios, features or steps, used for setup, teardown and screenshots on failure. In Cucumber they are Before and After hooks, and in Pytest-based tools you use fixtures and pytest hooks.

**68. What does your automation framework look like?**
Page Object Model for UI actions, a base page with explicit-wait helpers, Pytest fixtures for driver and login, config for environment details, data-driven tests with parametrization, BDD features where business readability matters, HTML reports, and a Jenkins pipeline that runs the suites. (Describe your own project the same way.)

**69. How do you handle test data?**
Keep it out of the test code: JSON, CSV or database seeds. Create what each test needs and clean up afterwards so tests do not depend on each other. Never hard-code real credentials, and read secrets from environment variables or the CI credential store.

**70. How do you design a framework from scratch?**
Choose the language and tools, define a folder structure, create a base page and driver factory, add config for multiple environments, reporting and logging, failure screenshots, data handling, CI integration, and a README so others can run it. Start with smoke tests and grow.
