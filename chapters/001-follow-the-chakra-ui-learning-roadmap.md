# Chapter 001 - Follow the Chakra UI Learning Roadmap

## What you will learn

This course teaches you how to build clear, responsive, and accessible React interfaces with Chakra UI. You will begin with setup and basic components, then learn styling, layouts, forms, overlays, theming, accessibility, testing, and complete interface projects.

The examples in this course use the current Chakra UI v3 component style. Chakra UI v3 uses composable component parts for several controls, so some examples look different from older projects. Check which major version your project uses before copying an example.

## What Chakra UI does

Chakra UI is a React component library. It gives you building blocks such as buttons, text fields, dialogs, menus, and layout containers. You combine these pieces and set their appearance with component props.

A regular HTML button might look like this:

```jsx
<button className="primary-button">Save profile</button>
```

A Chakra UI button uses a component and props:

```jsx
<Button colorPalette="blue">Save profile</Button>
```

The second example describes the role and appearance of the button in the component itself. You still use React and JavaScript or TypeScript to control what happens when the button is clicked.

## A simple mental model

A Chakra UI page is still a React page:

1. React decides which components to render.
2. Chakra UI components provide interface elements and styling behavior.
3. Your application state determines the content and interactions.
4. Accessibility and responsive choices help more people use the interface.

For example, a sign-up form may use a Chakra `Stack` to arrange fields, `Input` for text, `Button` to submit, and React state to store values and show feedback.

## Course path

The chapters build from fundamentals toward complete projects:

- **Start here**: React and TypeScript prerequisites, project setup, provider configuration, and first components.
- **Style and layout**: style props, spacing, colors, typography, responsive values, Flex, Grid, and reusable layouts.
- **Build interfaces**: buttons, icons, forms, tables, alerts, menus, dialogs, tabs, navigation, and data states.
- **Customize and polish**: design tokens, themes, recipes, color mode, motion, accessibility, and component composition.
- **Ship reliable work**: testing, performance, server rendering, migration, debugging, and production checks.
- **Practice**: guided projects, a glossary, and a study plan.

## What you should know first

You can learn the basic concepts without being an expert, but it helps to understand:

- HTML elements such as headings, links, buttons, and forms.
- CSS ideas such as color, spacing, sizing, and layout.
- JavaScript variables, functions, arrays, objects, and events.
- React components, props, and state.

If React is new to you, first learn how a component returns markup and how props pass information into it. Example:

```jsx
function WelcomeMessage({ name }) {
  return <p>Welcome, {name}!</p>;
}

<WelcomeMessage name="Mina" />
```

The component receives `name` as a prop and displays a personalized message. Chakra UI does not replace React. It gives React interfaces ready-made building blocks.

## How to study each chapter

1. Read the explanation once to understand the goal.
2. Type the examples yourself instead of only copying them.
3. Change one prop and predict what will happen.
4. Attempt every exercise before reading the answer.
5. Complete the coding challenge, then compare your result with the solved version.
6. Check the installed Chakra UI major version before adapting a snippet.
7. Test your interface at a narrow and wide screen size and with keyboard navigation.

### Example: change one prop

Start with:

```jsx
<Button colorPalette="teal" size="md">Continue</Button>
```

Try changing `size` to `lg`, then change `colorPalette` to another palette already available in your theme. Predict the result before refreshing the page. The purpose is to connect each prop to visible behavior.

## Safe project habits

- Keep components small enough to understand.
- Use clear names such as `ProfileForm` or `CourseCard`.
- Do not use a button when the action is actually navigation. Use a link for navigation and a button for an action.
- Give form controls labels and helpful error messages.
- Do not remove keyboard focus indicators just to make a design look cleaner.
- Prefer design tokens over repeated one-off values when building a consistent interface.
- Test empty, loading, success, and error states, not only the ideal screen.

## Exercise 1: identify the library's role

**Question:** Does Chakra UI replace React?

**Answer:** No. React still provides components, props, state, and rendering. Chakra UI provides React components and styling tools that you use inside a React application.

## Exercise 2: understand props

**Question:** In `<Button colorPalette="blue">Save</Button>`, which part provides the button label?

**Answer:** The text `Save` between the opening and closing tags is the button label. `colorPalette="blue"` is a prop that controls its color styling.

## Exercise 3: choose a semantic element

**Question:** A user presses a control to submit a form. Should it be a link or a button?

**Answer:** A button, because it performs an action. A link is for navigating to another location.

## Exercise 4: pick a useful test

**Question:** A card looks correct on a large monitor. Name two more checks before calling it finished.

**Answer:** Check it at a narrow screen width and use keyboard navigation to confirm that interactive controls can be reached and operated. Also check text contrast and screen-reader names where relevant.

## Solved coding challenge: create a study checklist

Use JavaScript to store course tasks, count the completed ones, and print the next task. This example uses local data and does not require a Chakra UI project.

```js
const tasks = [
  { title: "Review React props", done: true },
  { title: "Set up the Chakra provider", done: false },
  { title: "Build a responsive card", done: false },
];

const completedCount = tasks.filter((task) => task.done).length;
const nextTask = tasks.find((task) => !task.done);

console.log(`Completed: ${completedCount}/${tasks.length}`);
console.log(`Next: ${nextTask.title}`);
```

**Output:**

```text
Completed: 1/3
Next: Set up the Chakra provider
```

`filter` selects every completed task, so its result length is the completed count. `find` returns the first task that is not complete. In a real app, this information could be displayed inside Chakra UI components.

## Key takeaways

- Chakra UI provides React interface components and styling tools.
- React still manages component logic, props, and state.
- This course uses Chakra UI v3 examples, so confirm the major version in your project.
- Practice by predicting a change, trying it, and checking the result.
- Responsive behavior, semantic elements, keyboard use, and clear labels are part of a finished interface.
