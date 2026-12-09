# Chapter 009 - Arrange Content with Stack and Flex

## What you will learn

Layout decides how interface pieces sit beside or below one another. Chakra UI's `Stack` and `Flex` make common one-dimensional layouts easier to express. Use `Stack` for a simple row or column with space between children. Use `Flex` when you need direct control over alignment, wrapping, and how items use available space.

## 1. A vertical Stack

A `Stack` arranges its children vertically by default:

```tsx
import { Button, Heading, Stack, Text } from "@chakra-ui/react";

function LessonIntro() {
  return (
    <Stack gap="4">
      <Heading size="lg">Learn layout</Heading>
      <Text>Start by arranging content in a clear order.</Text>
      <Button colorPalette="teal" alignSelf="start">Begin</Button>
    </Stack>
  );
}
```

`gap` controls the space between each child. It does not add padding around the stack itself. Add `p` when the container needs inner space.

## 2. Change the Stack direction

Set `direction` to arrange children in a row:

```tsx
<Stack direction="row" gap="3" align="center">
  <Button>Save</Button>
  <Button variant="outline">Cancel</Button>
</Stack>
```

A horizontal stack is useful for related actions. For a row that needs more detailed flex behavior, choose `Flex`.

## 3. Use Flex for alignment

`Flex` exposes common flexbox controls such as `align`, `justify`, and `direction`:

```tsx
import { Flex, Text } from "@chakra-ui/react";

function CourseHeader() {
  return (
    <Flex align="center" justify="space-between" gap="4">
      <Text fontWeight="bold">UI Foundations</Text>
      <Text>6 lessons</Text>
    </Flex>
  );
}
```

`align="center"` aligns items on the cross axis. `justify="space-between"` distributes the available space between them. `gap` preserves a minimum gap if the layout becomes tight.

## 4. Let items wrap

A long row may overflow a small screen. Add `wrap="wrap"` when items are allowed to move to another line:

```tsx
import { Flex, Button } from "@chakra-ui/react";

function FilterButtons() {
  return (
    <Flex wrap="wrap" gap="3">
      <Button variant="outline">All lessons</Button>
      <Button variant="outline">In progress</Button>
      <Button variant="outline">Completed</Button>
    </Flex>
  );
}
```

Wrapping is usually better than forcing a small screen to scroll horizontally for a few buttons. Check the resulting order and spacing at narrow widths.

## 5. Make an item grow or stay fixed

Flex children can use `flex="1"` to share remaining space or `flexShrink={0}` to resist shrinking:

```tsx
import { Flex, Input, Button } from "@chakra-ui/react";

function SearchBar() {
  return (
    <Flex gap="3" align="center">
      <Input flex="1" placeholder="Search lessons" />
      <Button flexShrink={0}>Search</Button>
    </Flex>
  );
}
```

The input can grow to use available width. The button keeps its needed width. If no room remains, the parent may need to wrap or switch to a vertical layout.

## 6. Choose Stack or Flex

Use `Stack` when you want a straightforward group with consistent spacing:

```tsx
<Stack gap="4">
  <Heading>Profile</Heading>
  <Text>Update your learning goals.</Text>
</Stack>
```

Use `Flex` when you need a row, alignment, wrapping, or flexible item sizing:

```tsx
<Flex align="center" justify="space-between" wrap="wrap" gap="4">
  <Heading size="md">My courses</Heading>
  <Button>Add course</Button>
</Flex>
```

Both components are capable of many layouts. Choose the simpler one that expresses your intent.

## 7. Responsive direction

A row that works on a desktop may be too cramped on a phone. Responsive values can change direction at a breakpoint:

```tsx
<Stack direction={{ base: "column", md: "row" }} gap="4" align="stretch">
  <Box flex="1">Course details</Box>
  <Box flex="1">Progress summary</Box>
</Stack>
```

The content stacks vertically at the base size and sits in a row from medium screens up. Start with a usable narrow layout, then add wider arrangements as needed.

## 8. A responsive header example

```tsx
import { Button, Flex, Heading, Stack, Text } from "@chakra-ui/react";

function DashboardHeader() {
  return (
    <Flex
      as="header"
      align={{ base: "stretch", md: "center" }}
      justify="space-between"
      direction={{ base: "column", md: "row" }}
      gap="4"
      p="5"
      borderBottomWidth="1px"
    >
      <Stack gap="1">
        <Heading size="md">Learning dashboard</Heading>
        <Text color="gray.600">Track your progress</Text>
      </Stack>
      <Button colorPalette="teal" alignSelf={{ base: "start", md: "auto" }}>
        Add lesson
      </Button>
    </Flex>
  );
}
```

`direction` changes with screen width. `align` also adapts: the narrow layout stretches its header contents, while the wider layout centers them. The button aligns to the start on narrow screens.

## 9. Common layout mistakes

- **Adding margin to every child:** use `gap` for consistent spacing between siblings.
- **Using `space-between` with only one item:** it has no visible effect without multiple children.
- **Forgetting wrapping:** long button rows can overflow on narrow screens.
- **Assuming `flex="1"` fixes every overflow:** also inspect long text, minimum widths, and whether wrapping is appropriate.
- **Using row direction as the only layout:** test smaller viewports and switch to a column where needed.
- **Confusing `align` and `justify`:** `align` affects the cross axis, `justify` distributes along the main axis.

## Exercises with answers

### Exercise 1: Pick a component

You need a simple vertical group of a heading, paragraph, and button. Which component is the clearest choice?

**Answer:** `Stack` with its default vertical direction.

### Exercise 2: Align a header

Place a title at the start and an action button at the end of a row, centered vertically.

**Answer:**

```tsx
<Flex align="center" justify="space-between" gap="4">
  <Heading size="md">Courses</Heading>
  <Button>Add</Button>
</Flex>
```

### Exercise 3: Prevent action row overflow

How can three filter buttons move to a second line when space is limited?

**Answer:** Use `Flex wrap="wrap" gap="3"` around the buttons.

### Exercise 4: Let the input grow

Which prop lets a search input fill remaining row space?

**Answer:** `flex="1"` on the input.

### Exercise 5: Explain `gap`

Does `gap="4"` add outside margin around the Flex container?

**Answer:** No. It creates space between the flex children. Use padding or margin for space around the container.

### Exercise 6: Change the layout for mobile

Write a direction that is vertical at base and horizontal at `md`.

**Answer:** `direction={{ base: "column", md: "row" }}`.

## Coding challenge: Build a responsive course toolbar

Create a toolbar with a title, subtitle, and two buttons. Stack content on a phone, arrange it in a row on wider screens, and let buttons wrap when needed. One solution:

```tsx
import { Button, Flex, Heading, Stack, Text } from "@chakra-ui/react";

function CourseToolbar() {
  return (
    <Flex
      direction={{ base: "column", md: "row" }}
      align={{ base: "stretch", md: "center" }}
      justify="space-between"
      gap="4"
      p="5"
      borderWidth="1px"
      borderRadius="lg"
    >
      <Stack gap="1">
        <Heading size="md">My learning path</Heading>
        <Text color="gray.600">Three courses in progress</Text>
      </Stack>
      <Flex wrap="wrap" gap="2">
        <Button colorPalette="teal">Continue</Button>
        <Button variant="outline">View all</Button>
      </Flex>
    </Flex>
  );
}
```

Test a narrow viewport. The toolbar should become a column and keep both buttons reachable without horizontal scrolling.

## Key takeaways

- `Stack` is a clear choice for a simple spaced column or row.
- `Flex` gives direct control over direction, alignment, wrapping, and flexible sizing.
- Use `gap` for space between children.
- Make narrow screens work first, then adjust direction and alignment for larger screens.
