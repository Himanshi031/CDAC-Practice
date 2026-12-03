**SOFTWARE TESTING**

**----------------**



Software testing is the process of evaluating software to identify defects and verify that its behaviour meets specified requirements.



* Can be performed manually or using automation tools.
* Covers functional and non-functional requirements.
* Can be performed throughout the software development lifecycle (SDLC).



**Need for Software Testing**

**-------------------------**



* Identifies defects before software release.
* Reduces the risk of production failures.
* Helps protect sensitive data against security vulnerabilities.
* Reduces the cost of fixing defects through early detection.
* Improves software reliability and user experience.



**Types of Software Testing**

**-------------------------**



* **Manual Testing :** Manual testing is a testing technique in which testers check software functionality without using automated scripts.



* **Automated Testing :** Automation testing uses scripts and testing tools to perform predefined tests automatically.





**Imp**

**---**

* Test case defines inputs, conditions, execution steps and expected results.
* Test scenario describes a functionality or workflow to be tested.
* Test suite groups related test cases.
* Test plan defines testing objectives, scope, resources and schedule.
* Defect represents a flaw in a software work product.
* Regression testing checks whether software changes have adversely affected existing functionality.





**Common Software Testing Tools**

**-----------------------------**



* Selenium automates web browser interactions.
* Playwright supports cross-browser end-to-end testing.
* TestNG provides test execution, grouping and reporting for Java.
* Postman supports API testing and response validation.
* Apache JMeter supports load and performance testing.
* Jira supports defect tracking and project management.
* BrowserStack provides cloud-based browser and device testing.





**## Principles of Software Testing**

&#x20;  **------------------------------**



* **Testing shows the presence of Defects:** Testing reduces the number of defects but does not eliminate them entirely.



* **Exhaustive Testing is not Possible:** We test only a subset of cases and assume the system will behave correctly for untested inputs as well.



* **Early Testing :** Testing should begin as early as possible in the Software Development Life Cycle (SDLC). Detecting defects in early stages, such as requirement analysis, is more cost-effective and prevents defects from becoming more complex later.



* **Defect Clustering :** In most projects, a small number of modules contain the majority of defects. This follows the Pareto Principle, which states that approximately 80% of defects are found in 20% of modules.



* **Pesticide Paradox :** Repeated execution of the same test cases will eventually stop finding new defects. To discover new bugs, test cases must be regularly reviewed, updated, and improved.



* **Testing is Context-Dependent :** Testing strategies vary depending on the type of software. For example, web applications, mobile applications, and safety-critical systems all require different testing approaches.



* **Absence of Errors Fallacy :** If a system is developed without defects but fails to meet user requirements or business needs, it is still considered a failure. Software must be both bug-free and useful to the end user.





**Software Testing Life Cycle (STLC)**

**----------------------------------**



The Software Testing Life Cycle (STLC) is a structured process that defines the activities involved in planning, designing, executing and evaluating software tests.



* Each phase has specific entry criteria, exit criteria and deliverables.
* Supports requirement traceability and test coverage measurement.
* Can be adapted to different software development methodologies.



**Phases of STLC**

**--------------**



It consists of 6 commonly followed phases:



**Requirement Analysis** -> **Test Planning** -> **Test Case Development** -> **Test Environment** **Setup** -> **Test Execution** -> **Test Closure** 





**1. Requirement Analysis**

Testers review functional and non-functional requirements to identify testable conditions, ambiguities and testing needs.



* Identify testing requirements and clarify doubts with stakeholders.
* Create an initial Requirement Traceability Matrix (RTM).



**Deliverable:** Initial RTM.



**2. Testing Planning**

The testing team defines the scope, strategy, resources, schedule and tools required for testing.



**Deliverable:** Test Plan.



**3. Test Case Development**

Testers design and review test cases, prepare test data and update the RTM to map test cases to requirements.



**Deliverables:** Test Cases, test data and updated RTM.



**4. Test Environment Setup**

The required hardware, software, tools and network configurations are prepared. Smoke testing can be performed to verify environment readiness.



**Deliverable:** Configured test environment and readiness report.



**5. Test Execution**

Testers execute test cases and compare actual results with expected results.



* Report and track identified defects.
* Retest resolved defects to verify fixes.
* Perform relevant regression testing to check whether fixes affect existing functionality.



**Deliverables:** Test execution results, defect reports and updated RTM.



**6. Test Cycle Closure**

The testing team evaluates test coverage, defect status and whether the defined exit criteria have been met. Lessons learned are documented for future testing cycles.



**Deliverable:** Test Closure Report.



**Note:** STLC phases can overlap or repeat depending on the development methodology and project requirements.





**Entry and Exit Criteria in STLC**



Entry criteria define the conditions required to start a phase, while exit criteria define the conditions required to complete it. These criteria differ for each phase.



**Difference Between STLC v/s SDLC**







### **How Software Testing Is Classified**

### **----------------------------------**

&#x20;

* **Based on Execution Method: Manual Testing and Automation Testing.**



* **Based on Testing Technique: Black Box Testing, White Box Testing, and Gray Box Testing.**



* **Based on Testing Level: Unit Testing, Integration Testing, System Testing, and Acceptance Testing.**



* **Based on Testing Purpose: Functional Testing and Non-Functional Testing.**





**Types Based on Execution Method**

**-------------------------------**



Software testing can be classified based on how test cases are executed, either manually by testers or automatically using testing tools and scripts.



**Manual Testing**

**--------------**

Manual Testing is a software testing technique in which testers execute test cases manually without using automation scripts or tools.



* Helps identify UI/UX issues related to layout, design, and text.
* Does not require developing automation scripts or frameworks.
* Easily adapts to frequent or unexpected changes in the application.



**Automation Testing**

**------------------**

Automation Testing is a testing technique in which test cases are executed using scripts and automation tools. It is mainly used for repetitive and time-consuming tests to improve efficiency, consistency, and test coverage.



* Runs tests automatically, saving time and effort.
* Enables the execution of a large number of test cases efficiently.
* Minimizes the effort required for repetitive testing tasks.





**Types Based on Testing Technique**

**--------------------------------**



**White Box Testing**

**-----------------**



White Box Testing is a software testing technique in which the internal structure, logic, and source code of an application are examined. It is typically performed by developers to verify that the code functions correctly and efficiently.



* Focuses on internal code, logic, and program structure.
* Requires knowledge of programming and code implementation.
* Helps identify errors in loops, conditions, paths, and data flow.



**Black Box Testing**

**-----------------**



Black-Box Testing is a software testing technique in which the functionality of an application is tested without knowledge of its internal code or structure. It focuses on inputs and expected outputs to verify whether the system behaves correctly.



* Focuses on the application's external functionality.
* Does not require knowledge of the internal code or implementation.
* Validates the application by comparing actual results with expected results.



**Gray Box Testing**

**----------------**



Gray Box Testing is a software testing technique that combines aspects of Black Box and White Box Testing. The tester has partial knowledge of the internal structure while testing the application from an external perspective.



* Combines functional and structural testing approaches.
* Requires partial knowledge of the application's internal implementation.
* Helps identify defects related to data flow and integration.





**Types Based on Testing Level**

**----------------------------**



**Unit Testing**

**------------**

Unit Testing verifies individual units or components, such as functions, methods, or classes, in isolation.



* Tests individual components independently.
* Helps identify defects early in development.
* Usually performed by developers.



**Integration Testing**

**-------------------**

Integration Testing verifies whether different modules or components work correctly together.



* Tests interactions between integrated components.
* Verifies data flow and communication between modules.
* Helps identify interface and integration defects.



**System Testing**

**--------------**

System Testing evaluates the complete and integrated application as a whole to verify that it meets specified requirements.



* Tests the complete system.
* Verifies functional and non-functional requirements.
* Identifies defects in the overall system behavior.



**Acceptance Testing**

**------------------**

Acceptance Testing verifies whether the software meets business and user requirements before release or deployment.



* Validates the software against business requirements.
* Often performed by users, clients, or business stakeholders.
* Determines whether the software is ready for release.



**Types Based on Testing Purpose**

**------------------------------**



Software testing can be classified based on the purpose of testing, such as validating functionality, performance, security, reliability, and other quality attributes.



**Functional Testing**

**------------------**

Functional Testing verifies whether the software functions according to the specified business requirements.



**Types of Functional Testing**



* **Smoke Testing:** Checks the basic and critical functionalities of a new build to determine whether it is stable enough for further testing.
* **Sanity Testing:** Performs a focused validation of specific changes or bug fixes to ensure they work as expected.
* **Regression Testing:** Verifies that recent changes or bug fixes have not negatively affected existing functionality.
* **Retesting:** Verifies whether a previously reported defect has been successfully fixed.
* **API Testing:** Verifies API functionality by validating requests, responses, data exchange, and business logic.
* **Interface Testing:** Verifies whether different systems or components communicate and exchange data correctly.



**Non-Functional Testing**

**----------------------**

Non-Functional Testing evaluates how well the software performs under different conditions. It focuses on quality attributes such as performance, security, usability, reliability, and scalability.



**Types of Non-Functional Testing**



* **Performance Testing:** Evaluates the speed, responsiveness, and stability of an application under different workloads.
* **Security Testing:** Identifies vulnerabilities and weaknesses that could compromise the application's security.
* **Usability Testing:** Evaluates how easy and intuitive the application is for users.
* **Reliability Testing:** Verifies whether the software performs consistently over a specified period.
* **Compatibility Testing:** Verifies that the application works correctly across different browsers, devices, operating systems, and environments.





**---Types of Performance Testing**



* **Load Testing:** Evaluates the application's performance under expected user load and normal working conditions. It helps identify performance bottlenecks before deployment.



* **Stress Testing:** Tests the system beyond its normal operating limits to determine its breaking point. It helps assess stability and error-handling capabilities under extreme conditions.



* **Spike Testing:** Measures how the application responds to sudden increases or decreases in user load. It ensures the system can handle unexpected traffic spikes effectively.



* **Endurance (Soak) Testing:** Checks the application's performance over an extended period under a sustained workload. It helps identify memory leaks and resource utilization issues.



* **Volume Testing:** Evaluates the system's ability to handle large volumes of data. It ensures that performance remains acceptable as the amount of data increases.



**---Types of Integration Testing**



* **Big Bang Integration Testing:** All modules are integrated simultaneously and tested as a complete system. While simple to implement, identifying the source of defects can be challenging.



* **Incremental Integration Testing**



**Top-Down Integration Testing:** Testing begins with the top-level modules and progressively integrates lower-level modules. Stub programs are used to simulate modules that are not yet developed.



**Bottom-Up Integration Testing:** Testing starts with the lowest-level modules and gradually moves upward. Driver programs are used to simulate higher-level modules during testing.



**Sandwich (Hybrid) Integration Testing:** This approach combines both Top-Down and Bottom-Up testing methods. It can allow modules at different levels to be tested simultaneously.





**Other**

**-----**



**Alpha Testing:** Testing performed internally in a controlled environment before the software is released to external users.



**Beta Testing:** Testing performed by selected real users in a real-world environment before the final release.



**Exploratory Testing:** An unscripted approach in which testers explore the application and design tests based on their observations.



**Ad Hoc Testing:** Informal testing performed without predefined test cases to identify unexpected defects.



**Installation Testing:** Verifies that software can be installed, upgraded, and uninstalled successfully.



**Globalization Testing:** Verifies that an application supports multiple languages, regions, and cultural settings.



**Localization Testing:** Ensures that an application is correctly adapted for a specific language, region, or culture.



**Graphical User Interface Testing:** Validates the appearance and functionality of user interface elements such as buttons, menus, forms, and layouts.



**Accessibility Testing:** Verifies whether an application can be effectively used by people with disabilities.



**End-to-End Testing:** Tests complete application workflows from start to finish.





