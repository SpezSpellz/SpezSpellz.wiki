# Code Review Procedure
Date: **31/10/2024**  
Author: **Pawat Sarnchawanakit**

This document outlines the steps and guidelines for conducting code reviews on SpezSpellz.

## Review Scope

The code review will focus on ensuring that the code meets the project's coding standards, is well-organized, efficient, and follows best practices.

### Preparation

Before starting the code review, make sure you have:

1. Familiarity with the Django framework and its ecosystem.
2. A thorough understanding of the project's requirements and functionality.
3. The necessary tools and dependencies installed on your local machine (e.g., PyCharm, VSCode, pip, Discord).
4. The entire project codebase is committed to a Git repository.
6. Linters installed (flake8, mypy, and ruff)
7. Install a code coverage tool like coverage
8. One member of the review team must install a screen and voice recorder to record the meeting (e.g., OBS).

### Review Process

1. First, all team members will join a discord call where one team will record the screen and voice
2. Running unit tests - running unit tests using python manage.py test
3. Basic linting - we will run all the linters by using python lint.py
4. Run code coverage tool to find test coverage.
5. Code Analysis - Walk through the code and perform a thorough analysis of each file or module. Look for:
    	- Proper indentation, spacing, and naming conventions.
    	- Correct usage of Django's built-in models, views, templates, and other components.
    	- Appropriate error handling mechanisms.
    	- Code organization and modularity.
	- Code smells as described in https://refactoring.guru/refactoring/smells 
	- Inappropriate identifier names such as “gay” “shit” “ass” and names that do not describe the function, variable, classes, etc.
	- Unnamed magic numbers
6. Functionality Review: Verify that the code works as expected and meets the project's requirements. Test the functionality
thoroughly to ensure that:
	- The user cannot trigger an error or crash the application in any way thorough web request
	- The user cannot execute arbitrary code on the server running this application.
    	- All routes are correctly handled.
    	- Views return the correct data and no duplicated data.
    	- Templates render correctly.
7. Performance Optimization: Look for opportunities to optimize performance, such as:
    	- Using caching mechanisms.
    	- Optimizing database queries.
	- Reducing number of requests.
8. Security Review: Check for potential security vulnerabilities, including:
        	- Cross-site scripting (XSS) vulnerabilities.
	- Remote code execution (RCE) vulnerabilities.
    	- Authentication and authorization mechanisms.
	- Possible denial of service attacks.

## Code Standards

During the review, ensure that the code adheres to the standards specified in the [coding guidelines](./Project-Plan#coding-guidelines):

### Code Quality Metrics

Use the following metrics to evaluate the quality of the code:

1. Readability: How easy is it to understand the code? Are the comments clear and concise?
2. Maintainability: How easily can you modify or extend the code without introducing bugs or performance issues?
3. Testability: Are there sufficient tests in place to ensure the code behaves as expected? (criteria: > 50% coverage)


## Review Checklist


Category|Criteria
--|--
Code Quality|All members in the team can understand the code and be able to easily add features onto it.
Functionality|Does the code meet the project's requirements?
Performance|Are there opportunities for performance optimization? (lower number of request, send less data, less database queries, use more efficient data structures)
Security|Are there any potential security vulnerabilities that need to be addressed?
Style|Does the code adhere to the [coding guidelines](./Project-Plan#coding-guidelines) specified in the github wiki?



## Post-Review

After completing the review, create a detailed report outlining:

1. Findings: List any issues or concerns found during the review (The recording may be used for this).
2. Recommendations: Provide suggestions for improvement based on the findings.
3. Next Steps: Outline the actions required to address any outstanding issues.
4. Summary: Write a summary of the review which will include the following:
Date of which the review was conducted
What was reviewed, include commit hash
List of issues and important points - This can include defects, unanswered questions, suggestions for improvements, and more.
Write details of issues in your issue tracker.
Write issue number and a brief description in the summary.
Ex: “#42. Exception not handled or reported”
