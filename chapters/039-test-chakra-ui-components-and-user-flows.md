# Chapter 039 - Test Chakra UI Components and User Flows

## What you will learn

Tests help confirm that a component behaves as a learner expects. Good interface tests focus on visible content, accessible names, and user actions instead of private implementation details. This chapter demonstrates testing a Chakra button and a form using React Testing Library style tools.

## 1. Test behavior, not styling internals

A useful test asks what a user can observe:

- Is the heading visible?
- Can the user find the button by its accessible name?
- Does clicking the button update the screen?
- Does an invalid form show a helpful error?

Avoid tests that depend on Chakra's generated class names. Those are implementation details and may change while the interface behavior stays the same.

## 2. Example component to test

```tsx
function LessonCounter() {
  const [count, setCount] = useState(0);
  return (
    <section>
      <Heading>Completed lessons</Heading>
      <Text>{count}</Text>
      <Button onClick={() => setCount((value) => value + 1)}>Complete one lesson</Button>
    </section>
  );
}
```

The test should verify the visible count changes after a user clicks the named button.

## 3. Set up a test render helper

A Chakra component should be rendered under the provider used by the app. Create a shared helper for tests:

```tsx
// test-utils.tsx
import { ChakraProvider, defaultSystem } from "@chakra-ui/react";
import { render } from "@testing-library/react";
import type { PropsWithChildren, ReactElement } from "react";

function Wrapper({ children }: PropsWithChildren) {
  return <ChakraProvider value={defaultSystem}>{children}</ChakraProvider>;
}

export function renderWithChakra(ui: ReactElement) {
  return render(ui, { wrapper: Wrapper });
}
```

If the application has a custom theme system, use that same system in the helper. The wrapper should match the environment needed by the component while remaining small.

## 4. Test an interaction

```tsx
import { screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { renderWithChakra } from "./test-utils";

test("increments the completed lesson count", async () => {
  const user = userEvent.setup();
  renderWithChakra(<LessonCounter />);

  expect(screen.getByRole("heading", { name: "Completed lessons" })).toBeInTheDocument();
  expect(screen.getByText("0")).toBeInTheDocument();

  await user.click(screen.getByRole("button", { name: "Complete one lesson" }));

  expect(screen.getByText("1")).toBeInTheDocument();
});
```

Queries by role and accessible name resemble how people identify controls. Use async `userEvent` interactions so the test follows realistic event behavior.

## 5. Test a form error

```tsx
test("shows a name error after submitting an empty form", async () => {
  const user = userEvent.setup();
  renderWithChakra(<SignupForm />);

  await user.click(screen.getByRole("button", { name: "Continue" }));

  expect(screen.getByText("Enter your name.")).toBeInTheDocument();
  expect(screen.getByRole("textbox", { name: "Name" })).toHaveAttribute("aria-invalid", "true");
});
```

The test checks visible text and accessible invalid state. It does not check a particular CSS class or generated DOM structure.

## 6. Test loading, empty, and error states

For a data-driven component, test important branches separately:

```tsx
expect(screen.getByRole("status")).toHaveTextContent("Loading your courses");
expect(screen.getByText("No courses yet")).toBeInTheDocument();
expect(screen.getByRole("alert")).toHaveTextContent("Courses could not load");
```

Use the roles and text actually provided by your components. Each state should communicate a different outcome.

## 7. Keep tests independent

Each test should set up its own component and user. Avoid depending on another test's state or order. Mock network responses at the request boundary when testing a request flow, and clean up resources after the test.

## 8. Test accessible behavior

A useful interaction test can verify keyboard behavior:

```tsx
const user = userEvent.setup();
renderWithChakra(<CourseActions />);
await user.tab();
expect(screen.getByRole("button", { name: "Course actions" })).toHaveFocus();
await user.keyboard("{Enter}");
expect(screen.getByRole("menu")).toBeInTheDocument();
```

Composite widgets such as menus and tabs have specific keyboard patterns. Test the behavior your application relies on, not a random internal element order.

## 9. Common mistakes

- **Querying generated class names:** use roles, labels, and visible text.
- **Testing only that a component renders:** also test an important user action.
- **Using direct event dispatch for every interaction:** prefer realistic user interaction helpers.
- **Forgetting the provider:** wrap Chakra components in the same context as the app.
- **Testing implementation state instead of outcome:** assert what changed for the user.
- **Over-testing every style prop:** focus on meaningful behavior and accessibility.

## Exercises with answers

### Exercise 1: Choose a query

How should a test find a button labeled “Save course”?

**Answer:** `screen.getByRole("button", { name: "Save course" })`.

### Exercise 2: Test output

A click should change visible text from “0” to “1.” What should the test assert after clicking?

**Answer:** That the visible screen contains `1`, such as `expect(screen.getByText("1")).toBeInTheDocument()`.

### Exercise 3: Generated class names

Should a behavior test depend on a Chakra-generated CSS class name?

**Answer:** No. Query the element by role, label, or meaningful visible text.

### Exercise 4: Provider context

Why might a Chakra component need a provider in the test renderer?

**Answer:** It may consume the styling system or theme context supplied by the provider.

### Exercise 5: Validation test

What are two useful outcomes to verify for an invalid email field?

**Answer:** A specific visible error message and an invalid state or accessible association with the input.

## Coding challenge: Test a counter interaction

Write a test that renders the counter, finds its button by accessible name, clicks it, and checks the visible value increments. Solution:

```tsx
test("shows one completed lesson after clicking", async () => {
  const user = userEvent.setup();
  renderWithChakra(<LessonCounter />);

  const button = screen.getByRole("button", { name: "Complete one lesson" });
  await user.click(button);

  expect(screen.getByText("1")).toBeInTheDocument();
});
```

Import `screen`, `userEvent`, and `renderWithChakra`. Add the project's usual test imports and matchers. Run the test command configured in `package.json`.

## Key takeaways

- Test visible outcomes and accessible behavior.
- Query controls by roles and names rather than generated classes.
- Render Chakra components under the appropriate provider.
- Test loading, error, empty, and successful interaction paths where relevant.
- Keep tests independent and focused on meaningful user behavior.
