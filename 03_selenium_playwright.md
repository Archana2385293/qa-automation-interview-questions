# 3. Selenium and Playwright (Questions 36-55)

**36. What is Selenium WebDriver and how does it work?**
A library that controls a real browser through the browser's driver (ChromeDriver, GeckoDriver). The test sends commands over the W3C WebDriver protocol, the driver executes them in the browser and returns results.

**37. What locators does Selenium support and which do you prefer?**
ID, name, class name, tag name, link text, partial link text, CSS selector and XPath. I prefer ID or a stable data attribute, then CSS selector, and use XPath when I need to move up to a parent or match text.

**38. What is the difference between XPath and CSS selectors?**
CSS is usually faster and easier to read. XPath can traverse to a parent, find by text and use axes like following-sibling. Both can work for most cases.

**39. What is the difference between absolute and relative XPath?**
Absolute starts from the root (/html/body/div[1]/...) and breaks when the page structure changes. Relative starts anywhere with // and uses attributes, so it is more stable.

**40. What are the types of waits in Selenium?**
Implicit wait (global polling for elements), explicit wait (WebDriverWait with expected conditions for a specific condition) and fluent wait (explicit wait with custom polling and ignored exceptions). Avoid time.sleep because it slows tests and still flakes.

**41. Why should you not mix implicit and explicit waits?**
The timeouts can add up in unpredictable ways and cause very long or inconsistent waits. Pick explicit waits and keep implicit wait at zero.

**42. How do you handle dropdowns?**
For a standard select tag, use the Select class: select_by_visible_text, select_by_value or select_by_index. For custom dropdowns made from div elements, click to open and then click the option.

**43. How do you handle alerts, frames and multiple windows?**
Alerts: driver.switch_to.alert then accept() or dismiss(). Frames: driver.switch_to.frame(element) and switch_to.default_content() to leave. Windows: driver.window_handles and switch_to.window(handle).

**44. What is a StaleElementReferenceException and how do you fix it?**
The element was found but the page changed (refresh or re-render) so the reference is no longer valid. Fix it by locating the element again, or wait for a condition and retry the action.

**45. How do you handle dynamic elements?**
Use locators based on stable attributes, partial matches such as contains() or starts-with() in XPath, explicit waits for visibility or clickability, and avoid indexes that depend on position.

**46. How do you take screenshots and when?**
driver.save_screenshot(path). I capture one automatically on test failure in a conftest hook so the report shows what the page looked like.

**47. What is the Page Object Model and why use it?**
Each page or component gets a class holding its locators and actions. Tests call methods such as login_page.login(user, password). When the UI changes, you fix one class instead of every test, and tests stay readable.

**48. What is the difference between findElement and findElements?**
find_element returns one element and raises NoSuchElementException if missing. find_elements returns a list and returns an empty list if nothing matches, so it is useful for checking absence.

**49. How do you run tests in headless mode and in parallel?**
Headless: add the --headless=new argument to the browser options. Parallel: pytest-xdist (pytest -n 4) with each test creating its own driver, so tests must be independent.

**50. What are the limitations of Selenium?**
No built-in reporting or test runner, needs explicit waits, cannot automate desktop apps or captchas, and is more prone to flaky tests than newer tools. It handles only browsers.

**51. What is Playwright and how is it different from Selenium?**
A modern automation library from Microsoft. It auto-waits for elements to be actionable, supports Chromium, Firefox and WebKit with one API, has built-in tracing, network interception, and a very fast browser context model. Selenium has a larger ecosystem and language support and drives browsers via a separate driver.

**52. What is auto-waiting in Playwright?**
Before acting, Playwright checks the element is attached, visible, stable, enabled and able to receive events, and waits up to a timeout. That removes most manual waits.

**53. What are Playwright locators?**
page.get_by_role, get_by_text, get_by_label, get_by_test_id and page.locator with CSS or XPath. Role-based and test-id locators are the most stable.

**54. What is a browser context in Playwright?**
An isolated browser profile (cookies, storage, sessions) inside one browser instance. Each test gets a fresh context, which is cheap and makes tests independent.

**55. What is the Playwright trace viewer?**
A recording of a test run with screenshots, DOM snapshots, network calls and console logs for each step. It is the fastest way to debug a failure that happened in CI.
