# 1. Testing Fundamentals (Questions 1-20)

**1. What is the difference between verification and validation?**
Verification checks that we are building the product right (reviews, walkthroughs, static checks against the specification). Validation checks that we built the right product (running it and confirming it meets user needs).

**2. What is the difference between smoke, sanity and regression testing?**
Smoke is a quick check that the build is stable enough to test further (login, main pages open). Sanity is a narrow check that a specific fix or change works. Regression is a broader re-run of existing tests to confirm that new changes did not break old behaviour.

**3. What is the difference between severity and priority?**
Severity is how badly the defect affects the system (technical impact). Priority is how soon it should be fixed (business urgency). A typo in the company name on the home page is low severity but high priority. A crash in a rarely used report is high severity but may be low priority.

**4. Explain the defect life cycle.**
New, Assigned, Open, Fixed, Retest, then Verified/Closed if it passes. If it fails retest it is Reopened. Other states are Rejected (not a defect), Duplicate, Deferred and Cannot Reproduce. We track this in Azure DevOps or Jira.

**5. What is the difference between a test case and a test scenario?**
A scenario is a high-level thing to test ("user logs in"). A test case is a detailed set of steps, test data, expected result and preconditions for one situation ("login with a locked account shows the locked message").

**6. What are the test design techniques you use?**
Equivalence partitioning, boundary value analysis, decision tables, state transition testing and error guessing. For example, for an age field accepting 18-60, I test 17, 18, 19, 59, 60 and 61.

**7. What is boundary value analysis?**
Testing at the edges of valid ranges because defects cluster there. For a field that accepts 1-100, test 0, 1, 2, 99, 100 and 101.

**8. What is equivalence partitioning?**
Dividing inputs into groups that the system should treat the same, then testing one value from each group instead of every value. Valid, invalid-low and invalid-high groups are the basic example.

**9. What is the test pyramid?**
Many fast unit tests at the bottom, fewer API/service tests in the middle, and a small number of slow UI tests at the top. It keeps feedback fast and maintenance cost low. UI automation should cover critical user journeys, not everything.

**10. What is the difference between functional and non-functional testing?**
Functional testing checks what the system does (features, business rules). Non-functional testing checks how it behaves: performance, security, usability, accessibility, compatibility and reliability.

**11. What is exploratory testing and when do you use it?**
Simultaneous learning, test design and execution without scripted cases. I use it on new features, after automated regression passes, and when the requirements are unclear, because it finds issues scripts miss.

**12. What is UAT?**
User Acceptance Testing. Business users or the client verify that the system meets their needs before go-live. QA supports it by preparing environments, test data and tracking the issues raised.

**13. What is the difference between retesting and regression testing?**
Retesting re-runs the exact failed test after a fix to confirm the defect is gone. Regression runs other related tests to confirm the fix did not break anything else.

**14. What is a test plan and what does it contain?**
A document describing scope, approach, test types, environments, entry and exit criteria, resources, schedule, risks and deliverables. A test strategy is higher level and usually applies to the whole organisation or product.

**15. What are entry and exit criteria?**
Entry criteria are conditions to start testing (build deployed, test data ready, smoke test passed). Exit criteria are conditions to stop (all critical tests executed, no open blocker or critical defects, agreed pass rate reached).

**16. What is a traceability matrix?**
A table linking requirements to test cases (and defects). It shows coverage and helps assess the impact when a requirement changes.

**17. What is accessibility testing?**
Checking that people with disabilities can use the application: keyboard navigation, screen reader support, colour contrast, alt text and focus order, usually against WCAG guidelines. I have done accessibility testing as part of the web application work.

**18. What is cross-browser and compatibility testing?**
Verifying the application works across browsers, versions, devices and screen sizes. Automation can run the same suite on Chrome, Firefox and WebKit, and mobile views need device or emulator checks.

**19. How do you decide what to automate?**
Automate stable, repetitive, high-value and data-driven tests: regression, smoke, API checks. Do not automate one-off tests, frequently changing UI, or tests that need human judgement such as look and feel.

**20. How do you test when requirements are incomplete?**
Ask the product owner or developer, review similar features, document my assumptions, use exploratory testing, and raise the gaps in the sprint meeting rather than guessing silently.
