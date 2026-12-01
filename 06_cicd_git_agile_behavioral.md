# 6. CI/CD, Git, Agile and Behavioural (Questions 86-100)

**86. What is CI/CD and where does automation fit?**
Continuous Integration builds and tests every code change automatically. Continuous Delivery/Deployment releases it. Automated tests (smoke on every commit, regression nightly) are the safety net that makes the pipeline trustworthy.

**87. How do you run your tests in Jenkins?**
Create a pipeline job that checks out the code, installs requirements, runs pytest with a chosen marker, and archives the HTML report and screenshots. Use parameters for environment and suite, and a schedule or webhook as the trigger.

**88. What is a Jenkinsfile?**
A text file in the repository that defines the pipeline as code: stages (setup, test, report), parameters, environment and post actions. It keeps the pipeline versioned with the code.

**89. How do you manage test cases and defects in Azure DevOps or Jira?**
Write test cases linked to user stories, organise them in test plans and suites, run and record results, and raise bugs linked to the failed test and story with steps, expected and actual results, environment and evidence.

**90. What makes a good bug report?**
A clear title, environment and build, exact steps to reproduce, expected versus actual result, severity, screenshots or logs, and whether it is reproducible every time. A developer should be able to reproduce it without asking me anything.

**91. Which Git commands do you use daily?**
git clone, status, add, commit, push, pull, branch, checkout or switch, merge, stash and log. Also know the difference between merge and rebase, and how to resolve a conflict.

**92. What is the difference between git fetch and git pull?**
Fetch downloads changes without changing your working files. Pull is fetch plus merge into your current branch.

**93. Explain Agile and your role in a sprint.**
Agile delivers in short iterations (sprints) with continuous feedback. As QA I join planning and refinement to clarify acceptance criteria, write test cases and automation alongside development, test during the sprint, take part in the daily stand-up, demo and retrospective.

**94. What is the difference between Scrum and Kanban?**
Scrum uses fixed-length sprints with defined roles and ceremonies. Kanban is a continuous flow limited by work-in-progress, with no fixed sprint.

**95. What quality reports do you share and why?**
Weekly, monthly and quarterly status reports (WSR, MBR, QBR) covering test execution progress, pass rate, defects by severity and status, automation coverage, risks and blockers. They help stakeholders decide on release readiness.

**96. Walk me through your current project.**
Use this structure: client and application (SHELL web and mobile applications), your role (QA automation), the tools (Python, Selenium, Pytest, Cucumber BDD, Postman, SQL, Jenkins, Azure DevOps, Jira), what you personally automated (for OneFPS: regression for search, filters, smart pricing and report generation), and one result in your own numbers. Keep it to two minutes.

**97. How did you test AI Copilot features?**
Tested prompts and responses for relevance and accuracy, checked suggestion quality for different inputs, including empty, long and unusual prompts, verified the user interaction flow, and logged inconsistent answers as defects. AI output is not fully deterministic, so assertions focus on required content and behaviour instead of exact text.

**98. Tell me about a difficult bug you found, or a time you disagreed with a developer.**
Use the STAR method: Situation, Task, Action, Result. Describe a real example, stay factual, show that you reproduced it with evidence, discussed it calmly, and reached an outcome. Prepare two such stories in advance.

**99. How do you handle tight deadlines or a release with open defects?**
Prioritise by risk: run smoke and critical-path tests first, report open defects with severity and impact, make the quality status clear to stakeholders, and let the business decide on go or no-go with full information.

**100. Why should we hire you, and where do you want to be in 3 years?**
Four-plus years of hands-on QA automation on client-facing applications, strong Python and Selenium skills, a working knowledge of API, SQL and CI, and I keep learning (Playwright, API automation, GitHub Actions) and build practice projects. In three years, a senior automation engineer who designs frameworks and mentors others.
