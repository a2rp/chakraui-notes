# Chapter 006 - Build Your First Chakra UI Page

## What you will learn

Now that the provider is connected, build a small page from Chakra UI components. You will practice choosing semantic elements, arranging content, adding spacing and color, and checking your page at a narrow screen size.

## 1. Start with the purpose of the page

Before choosing components, list what the learner needs to see and do. Our first page is a lesson welcome screen:

- a main heading that names the lesson
- a short description
- a list of three learning goals
- one clear action to begin

A simple outline helps keep the interface focused:

```text
Main page
└── Lesson introduction
    ├── Lesson label
    ├── Heading
    ├── Description
    ├── Learning goals
    └── Start button
```

Chakra UI components still render HTML elements. Select elements that describe the job of the content, then style them with component props.

## 2. Build a first version

```tsx
import { Button, Heading, Stack, Text } from "@chakra-ui/react";

export default function App() {
  return (
    <Stack maxW="2xl" mx="auto" p="8" gap="5">
      <Text color="teal.700" fontWeight="bold">LESSON 01</Text>
      <Heading>Build your first Chakra UI page</Heading>
      <Text color="gray.600">
        Learn how small interface pieces work together to create a clear page.
      </Text>
      <Button colorPalette="teal" alignSelf="start">
        Start learning
      </Button>
    </Stack>
  );
}
```

`Stack` provides vertical layout and space between its children. `maxW` limits the line length, and `mx="auto"` centers the stack. `p` adds padding. `gap` separates child elements. `alignSelf="start"` keeps the button from stretching across the available width.

## 3. Use a semantic page structure

A semantic element describes the role of its content. `main` marks the primary page content, `section` groups a related part, and `ul` with `li` describes a list.

```tsx
import { Button, Heading, Stack, Text } from "@chakra-ui/react";

export default function App() {
  return (
    <Stack as="main" maxW="2xl" mx="auto" p="8" gap="8">
      <Stack as="section" gap="4" aria-labelledby="lesson-title">
        <Text color="teal.700" fontWeight="bold">LESSON 01</Text>
        <Heading id="lesson-title">Build your first page</Heading>
        <Text>Use a clear structure to help learners focus.</Text>
        <Button colorPalette="teal" alignSelf="start">Start learning</Button>
      </Stack>
    </Stack>
  );
}
```

The `as` prop changes the underlying HTML element while preserving Chakra styling. Use a semantic element when it matches the meaning. Do not choose an element only because its default appearance seems convenient.

## 4. Add a learning-goal list

```tsx
import { Button, Heading, List, Stack, Text } from "@chakra-ui/react";

export default function App() {
  return (
    <Stack as="main" maxW="2xl" mx="auto" p="8" gap="8">
      <Stack as="section" gap="4" aria-labelledby="lesson-title">
        <Text color="teal.700" fontWeight="bold">LESSON 01</Text>
        <Heading id="lesson-title">Build your first page</Heading>
        <Text>After this lesson, you can:</Text>
        <List.Root as="ul">
          <List.Item>Choose a component for each piece of content.</List.Item>
          <List.Item>Arrange items in a vertical layout.</List.Item>
          <List.Item>Style a button with a color palette.</List.Item>
        </List.Root>
        <Button colorPalette="teal" alignSelf="start">Start learning</Button>
      </Stack>
    </Stack>
  );
}
```

Chakra UI v3 uses compound list components such as `List.Root` and `List.Item`. Compound components work together to provide a complete pattern. Keep the root and items from the same component family.

## 5. Extract repeated or meaningful pieces

When a piece has its own purpose or may be reused, give it a name:

```tsx
import { List, Stack, Text } from "@chakra-ui/react";

type LearningGoalsProps = { goals: string[] };

function LearningGoals({ goals }: LearningGoalsProps) {
  return (
    <Stack gap="2">
      <Text fontWeight="semibold">You will practice:</Text>
      <List.Root as="ul">
        {goals.map((goal) => <List.Item key={goal}>{goal}</List.Item>)}
      </List.Root>
    </Stack>
  );
}
```

Use it from the page:

```tsx
const goals = [
  "Arrange content with a stack.",
  "Use readable spacing and color.",
  "Keep the main action easy to find.",
];

<LearningGoals goals={goals} />
```

For a list that may contain duplicate text, add a stable ID to each item and use that as the key instead of using the text.

## 6. Use a responsive layout

A page should remain usable on a phone. Chakra responsive props can change at breakpoints. A responsive object can express a small default and a larger-screen change:

```tsx
<Stack
  as="main"
  w="full"
  maxW="2xl"
  mx="auto"
  px={{ base: "4", md: "8" }}
  py={{ base: "6", md: "12" }}
  gap={{ base: "5", md: "8" }}
>
  {/* page content */}
</Stack>
```

The `base` values apply to the smallest size. The `md` values apply at the medium breakpoint and above. This mobile-first approach means the default layout is designed for narrow screens first.

Avoid fixed widths that force a page wider than a phone. Prefer `w="full"` with a `maxW` limit for centered content.

## 7. Add a secondary information card

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function PracticeTip() {
  return (
    <Box borderWidth="1px" borderRadius="lg" p="5" bg="gray.50">
      <Stack gap="2">
        <Heading size="md">Practice tip</Heading>
        <Text>Change one prop at a time, then observe how the page changes.</Text>
      </Stack>
    </Box>
  );
}
```

`Box` is a flexible container. It can hold other components and accepts style props. We will study its semantic and layout uses more deeply later. At this stage, remember that a box needs meaningful content and should not replace a semantic element when one fits.

## 8. Complete page example

```tsx
import { Box, Button, Heading, List, Stack, Text } from "@chakra-ui/react";

const goals = [
  "Create a clear heading and description.",
  "Group related content in sections.",
  "Use a responsive layout and one primary action.",
];

function PracticeTip() {
  return (
    <Box borderWidth="1px" borderRadius="lg" p="5" bg="gray.50">
      <Stack gap="2">
        <Heading size="md">Practice tip</Heading>
        <Text>Try changing a spacing value and compare the result.</Text>
      </Stack>
    </Box>
  );
}

export default function App() {
  return (
    <Stack
      as="main"
      w="full"
      maxW="2xl"
      mx="auto"
      px={{ base: "4", md: "8" }}
      py={{ base: "6", md: "12" }}
      gap="8"
    >
      <Stack as="section" gap="4" aria-labelledby="lesson-title">
        <Text color="teal.700" fontWeight="bold">LESSON 01</Text>
        <Heading id="lesson-title">Build your first Chakra UI page</Heading>
        <Text color="gray.600">
          Practice composing a clear, responsive interface from small pieces.
        </Text>
        <List.Root as="ul">
          {goals.map((goal) => <List.Item key={goal}>{goal}</List.Item>)}
        </List.Root>
        <Button colorPalette="teal" alignSelf="start">Start learning</Button>
      </Stack>
      <PracticeTip />
    </Stack>
  );
}
```

## 9. Common beginner mistakes

- **Making every component a `Box`:** choose a heading, paragraph, list, or button for its meaning.
- **Using a button for navigation:** use a link for navigation and a button for an action.
- **Adding many unrelated actions:** choose one primary action for the page's main goal.
- **Using fixed widths:** use a full-width container with a maximum width.
- **Forgetting keys:** every mapped list item needs a stable key.
- **Mixing older list APIs with current components:** use `List.Root` and `List.Item` consistently for this version.
- **Using color alone to explain status:** pair color with readable text or another visible cue.

## Exercises with answers

### Exercise 1: Choose a semantic element

Which element should contain the main unique content of a page?

**Answer:** Use `main`, for example `<Stack as="main">...</Stack>`.

### Exercise 2: Center a page section

Complete the props to create a full-width section with a maximum width of `48rem`, centered horizontally.

**Answer:**

```tsx
<Stack w="full" maxW="48rem" mx="auto">...</Stack>
```

### Exercise 3: Explain `gap`

What does `gap="4"` do on a stack?

**Answer:** It adds space between the stack's children. It does not add space around the outside edge of the stack.

### Exercise 4: Fix a repeated list

Why is this list incomplete, and how should it be written?

```tsx
{goals.map((goal) => <List.Item>{goal}</List.Item>)}
```

**Answer:** Each item needs a stable `key`:

```tsx
{goals.map((goal) => <List.Item key={goal}>{goal}</List.Item>)}
```

### Exercise 5: Make spacing responsive

Write padding that is `4` on small screens and `8` from the medium breakpoint up.

**Answer:** `px={{ base: "4", md: "8" }}`.

### Exercise 6: Button or link?

A control takes the learner to a different lesson page. Which semantic control should represent it?

**Answer:** A link, because it navigates to another location. A button is for an action such as saving, opening, or submitting.

## Coding challenge: Create a lesson introduction page

Build a responsive lesson page with a title, a three-item objective list, a practice-tip card, and one action button. The complete solution is the `App` example in Section 8. Check your result by verifying that the page has a single main region, the list has three stable keys, the button is easy to find, and the content has comfortable side padding on a narrow screen.

## Key takeaways

- Start by deciding what the page should help the user understand or do.
- Use semantic HTML elements through Chakra's `as` prop.
- Use `Stack` to organize a simple vertical page and `gap` to space its children.
- Use responsive values with a small-screen default.
- Turn repeated content into data and give each rendered item a stable key.
