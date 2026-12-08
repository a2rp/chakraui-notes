# Chapter 002 - Understand Chakra UI Components

## What you will learn

This chapter explains what a UI component is, how Chakra UI components fit into React, and how to choose between a component prop and a regular HTML element. You will learn to read small component examples and build a reusable card.

## What is a component?

A component is a named piece of an interface. A header, search field, product card, and submit button can each be components. Components make an interface easier to reuse and change.

A basic React component returns JSX:

```jsx
function Greeting() {
  return <h1>Hello, learner!</h1>;
}
```

A Chakra UI component can be used inside that same JSX:

```jsx
import { Button, Heading, Stack } from "@chakra-ui/react";

function Greeting() {
  return (
    <Stack gap="4">
      <Heading size="lg">Hello, learner!</Heading>
      <Button colorPalette="teal">Start learning</Button>
    </Stack>
  );
}
```

`Stack` arranges its children in a vertical stack by default. `gap` controls space between them. `Heading` communicates a heading, and `Button` represents an action.

## Component anatomy

A component call has a name, props, and children:

```jsx
<Button colorPalette="blue" variant="solid">
  Save changes
</Button>
```

- `Button` is the component.
- `colorPalette` and `variant` are props.
- `Save changes` is the child content.

Props are inputs. They let the same component show different text or behavior.

```jsx
function CourseCard({ title, level }) {
  return (
    <Box borderWidth="1px" borderRadius="lg" p="4">
      <Heading size="md">{title}</Heading>
      <Text color="fg.muted">Level: {level}</Text>
    </Box>
  );
}
```

Use it with different information:

```jsx
<CourseCard title="React Basics" level="Beginner" />
<CourseCard title="Cloud Design" level="Intermediate" />
```

The layout stays the same while the props change.

## Chakra components and native elements

Chakra UI offers styled components, but native HTML remains important. Use the element that matches the meaning and behavior:

- Use `Heading` or a semantic heading for a section title.
- Use `Button` for an action.
- Use a link for navigation.
- Use a form control for user input.
- Use `Box` or a layout component for grouping when no more specific meaning fits.

Chakra components often render semantic elements, and some support a prop such as `as` to choose another element. Only change the rendered element when the new element has the correct meaning and keyboard behavior.

## Composition

Composition means building larger components from smaller ones. A product card can compose a heading, description, price, and button:

```jsx
function ProductCard({ product }) {
  return (
    <Stack borderWidth="1px" borderRadius="lg" p="5" gap="3">
      <Heading size="md">{product.name}</Heading>
      <Text>{product.description}</Text>
      <Text fontWeight="bold">${product.price}</Text>
      <Button colorPalette="blue">Add to cart</Button>
    </Stack>
  );
}
```

Keeping components focused makes them easier to test. If a component has many unrelated jobs, split it into smaller pieces.

## Controlled and uncontrolled ideas

A component is controlled when its important state is supplied by its parent. For example, a parent can own whether a dialog is open. An uncontrolled component manages some state internally. Chakra UI components can use either pattern depending on the component and props.

At first, think of state ownership as answering: "Which component should decide this value?" Keep state with the nearest parent that needs to coordinate it.

## Naming and file organization

Use names that describe purpose: `ProfileSummary`, `SearchForm`, `OrderStatus`. Component names begin with a capital letter in React. A project may keep each larger component in a separate file and group small, closely related parts together.

Avoid names like `Thing`, `Box2`, or `NewComponent` when a more descriptive name is available.

## Exercises

### Exercise 1: identify the component parts

**Question:** In `<Button variant="outline">Cancel</Button>`, identify the component, prop, and child.

**Answer:** `Button` is the component, `variant="outline"` is a prop, and `Cancel` is the child content.

### Exercise 2: select a semantic control

**Question:** A user activates a control to submit a form. What component type should represent it?

**Answer:** A button, because the control performs an action.

### Exercise 3: reduce duplication

**Question:** A page repeats the same course card markup six times with different course titles. What can reduce repeated layout code?

**Answer:** Create a reusable component such as `CourseCard` and pass each title and other differences as props.

### Exercise 4: choose state ownership

**Question:** Two sibling components need to know whether a shared dialog is open. Where should the open state usually live?

**Answer:** In their nearest common parent, which can pass the state and callbacks to both children.

## Solved coding challenge: make a reusable lesson card

The component receives a lesson object and displays its title, duration, and completion status.

```jsx
import { Badge, Box, Heading, Stack, Text } from "@chakra-ui/react";

function LessonCard({ lesson }) {
  return (
    <Box borderWidth="1px" borderRadius="lg" p="4">
      <Stack gap="2">
        <Heading size="md">{lesson.title}</Heading>
        <Text>{lesson.minutes} minutes</Text>
        <Badge colorPalette={lesson.done ? "green" : "gray"}>
          {lesson.done ? "Complete" : "Not started"}
        </Badge>
      </Stack>
    </Box>
  );
}

const lesson = { title: "Build your first card", minutes: 15, done: false };
```

For `lesson` above, the card shows **Build your first card**, **15 minutes**, and **Not started**. If `done` changes to `true`, the label becomes **Complete** and the badge palette changes.

## Key takeaways

- Components are reusable pieces of a React interface.
- Props provide values that change a component's content or appearance.
- Children are content placed between a component's opening and closing tags.
- Compose small, semantic components to build larger interfaces.
- Keep shared state in the nearest parent that needs to coordinate it.
