This page contains information about how we test the project.

# Testing Scope

When testing we focus on the core components: backend (Quarkus with MongoDB and Elasticsearch) and frontend (React). For data sources and importers used to gather data we just implement a few basic integration tests for testing the sanity of the setup. The primary objective is to validate system functionality and compatibility, following a Test-Driven Development (TDD) approach.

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

**Data Sources & Importers**

* Integration Testing
  * Objective: Test the sanity of the setup. Are the data soruces available/online, does the scraping work.
  * Out of scope: automated checking for correct structure of data gathered.

**System Testing**:

* The usability tests will be performed manually
* The end-to-end tests will be performed manually

## Testing goal

Get a converage of `~75%` for unit, component, and itegration tests.

# Summary of Tools

| **Type of Testing** | **Tools** |
|---------------------|-----------|
| Unit Testing (Backend) | JUnit, Mockito |
| Component Testing (Backend) | JUnit, Mockito |
| Integration Testing (Backend) | [REST-Assured](https://quarkus.io/guides/getting-started-testing) with Quarks |
| Integration Testing (Frontend) | [Vitest](https://vitest.dev/guide/) with [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [jsdom](https://github.com/jsdom/jsdom), and [jest-dom](https://github.com/testing-library/jest-dom) |
| Integration Testing (Import Service) | Python unittest |

# Test structure and documentation

## Best Practices

* Each test should focus on verifying a single behavior or feature.
* Ensure tests are independent, with no dependencies on each other.
* Adhere to established naming conventions for clarity and consistency.
* Add comments for tests with complex logic, edge cases, or critical components to improve readability and understanding.
* Use the Arrange-Act-Assert Pattern.

## Naming Conventions

To make test names more informative, a test name should clearly indicate both what is being tested and the expected outcome. Therefore the following convention should be used to name tests:

(test)\<Method name or feature\>\_\<scenario or condition\>\_should\<ExpectedOutcome\>

**Examples**:

* `public void testAdd_shouldContainAddedWord()`
* `public void testAdd_moreThanMax_shouldReplaceFirstWord()`
* `public void testRemove_Null_shouldThrowNullPointerException()`

## Arrange-Act-Assert Pattern

The Arrange-Act-Assert pattern is a structured approach to writing tests that improves readability and organization:

* **Arrange**: Set up the necessary objects, data, and preconditions for the test.
* **Act**: Execute the functionality or method being tested.
* **Assert**: Verify that the result matches the expected outcome.

This pattern keeps tests clean and focused by separating setup, execution, and verification steps.

### Examples

**Info**: Comments (Arrange, Act, Assert) can be omitted if the code is well-structured with clear separation and spacing.

**Backend**:

```java
    @Test
    void placeOrder_withValidOrder_returnsOrderConfirmation() {
        // Arrange
        OrderService orderService = new OrderService();
        Order validOrder = new Order("item123", 2);

        // Act
        OrderConfirmation confirmation = orderService.placeOrder(validOrder);

        // Assert
        assertThat(confirmation).isNotNull();
        assertThat(confirmation.getStatus()).isEqualTo("Confirmed");
        assertThat(confirmation.getOrderId()).isNotBlank();
    }
```

**Frontend**:

```jsx
describe('ExpandableText', () => {
  it('when Show More button is clicked should expand text', async () => {
    // Arrange
    render(<ExpandableText text={longText} />);

    // Act
    const button = screen.getByRole('button');
    const user = userEvent.setup();
    await user.click(button);

    // Assert
    expect(screen.getByText(longText)).toBeInTheDocument();
    expect(button).toHaveTextContent(/less/i);
  });
});
```

# System Testing

With the system tests we want to make sure that the core functionality of our app work from the perspective of a user. To document in [[End To End Tests|Development/Testing-Strategy/End-To-End-Tests]]

**Test structure**:

1. Test Case ID
2. Test Case Title

- Provide a brief, descriptive title summarizing the purpose of the test

3. Test Objective

* Explain what the test aims to verify in a single sentence

4. Preconditions

* List any setup steps or data requirements needed before executing the test, such as user roles, system states, or environmental configurations.

5. Test Steps

* Write step-by-step instructions for performing the test. Each step should be clear, concise, and numbered sequentially.

6. Expected Results

* Describe the expected outcome after performing each test step or the final result after completing the test.
* Expected results should be specific and measurable

7. Pass/Fail Criteria

* Define the specific criteria that determine whether the test has passed or failed based on the expected results.

8. Actual Results

* This is for recording what actually happened during the test.
* Leave this blank initially, and update it with the actual outcomes during the test execution.

9. Test Data

* Include any data or values specific to the test (e.g., usernames, passwords, or IDs) for consistency and repeatability.

10. Attachments or Screenshots (optional)

* Add any relevant screenshots, logs, or files that can help clarify the steps, setup, or outcomes.

11. Test Status

* Passed/Failed

12. Comments (optional)

## Example

| ID | Title | Objective | Preconditions | Test Steps | Expected Results | Pass/Fail Criteria | Actual Results | Test Data | Attachments/Screenshots | Test Status | Comments |
|----|-------|-----------|---------------|------------|------------------|--------------------|----------------|-----------|-------------------------|-------------|----------|
| TC-001 | Login with Valid Credentials | Verify that a registered user can successfully log in with correct credentials. | \- User account with valid username and password exists.<br>- User is logged out of the system. | \- Open the login page at `https://example.com/login`.<br>- Enter a valid username.<br>- Enter a valid password.<br>- Click the Login button. | \- The system redirects the user to the Dashboard page.<br>- The user’s profile icon is displayed in the top-right corner, indicating a successful login. | \- The test passes if the user is directed to the Dashboard and the profile icon appears.<br>- The test fails if the user receives an error message or is not redirected. | (To be filled in during test execution) | Username: `testuser`, Password: `password123` | \--- | \--- | \--- |

