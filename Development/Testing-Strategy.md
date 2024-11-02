This page contains information about how we test the project.

# Testing Scope
When testing we focus on the core components: backend (Quarkus with MongoDB and Elasticsearch) and frontend (React). The data sources and crawlers used to gather data are excluded from testing. The primary objective is to validate system functionality and compatibility, following a Test-Driven Development (TDD) approach.


**Backend**:
* Unit Testing
   * Tools: JUnit for testing, Mockito for mocking dependencies
* Component Testing
   * Tools: JUnit for testing, Mockito for mocking dependencies
* Integration Testing
   * Objective: Ensure the REST APIs work as expected
   * Tools: REST-Assured with Quarkus

**Frontend**:
* Integration Testing
  * Objective: Ensure that components are visible and display the right content under specific conditions
  * Tools: Vitest with React Testing Librart, jsdom, and jest-dom

**System Testing**:
* The usability tests will be performed manually
* The end-to-end tests will be performed manually

# Summary of Tools
| **Type of Testing** | **Tools** |
|-----|-----|
| Unit Testing (Backend) | JUnit, Mockito |
| Component Testing (Backend) | JUnit, Mockito |
| Integration Testing (Backend) | [REST-Assured](https://quarkus.io/guides/getting-started-testing) with Quarks |
| Integration Testing (Frontend) | [Vitest](https://vitest.dev/guide/) with [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [jsdom](https://github.com/jsdom/jsdom), and [jest-dom](https://github.com/testing-library/jest-dom) |