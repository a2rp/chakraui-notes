# Chapter 010 - Create Grids and Page Containers

## What you will learn

Use a container to control the width of a page section and a grid to arrange content in rows and columns. A grid is useful for cards, dashboards, and galleries where items should line up. A container keeps text and components from becoming too wide to read.

## 1. Keep content within a readable width

A centered container commonly uses a full width, a maximum width, and automatic horizontal margins:

```tsx
import { Box, Heading, Text } from "@chakra-ui/react";

function PageIntro() {
  return (
    <Box as="main" w="full" maxW="5xl" mx="auto" px="4" py="8">
      <Heading>Course library</Heading>
      <Text mt="3">Choose a course to continue learning.</Text>
    </Box>
  );
}
```

`w="full"` lets the container use available width. `maxW` prevents it from growing forever. `mx="auto"` centers it when there is extra room. The horizontal padding keeps content away from the edges on small screens.

## 2. Make a basic grid

A grid creates explicit columns and rows. In Chakra UI, use `Grid` and `GridItem`:

```tsx
import { Grid, GridItem } from "@chakra-ui/react";

function TwoColumnExample() {
  return (
    <Grid templateColumns="repeat(2, 1fr)" gap="4">
      <GridItem p="4" bg="blue.50">First</GridItem>
      <GridItem p="4" bg="teal.50">Second</GridItem>
      <GridItem p="4" bg="purple.50">Third</GridItem>
      <GridItem p="4" bg="orange.50">Fourth</GridItem>
    </Grid>
  );
}
```

`repeat(2, 1fr)` creates two equal columns. `1fr` means one share of available grid space. `gap` adds space between both rows and columns.

## 3. Make the grid responsive

A fixed two-column grid can become cramped on a phone. Set columns by breakpoint:

```tsx
<Grid
  templateColumns={{ base: "1fr", sm: "repeat(2, 1fr)", lg: "repeat(3, 1fr)" }}
  gap="5"
>
  {courses.map((course) => (
    <GridItem key={course.id}>{course.title}</GridItem>
  ))}
</Grid>
```

This displays one column by default, two columns at a small breakpoint, and three at a large breakpoint. Choose breakpoints based on when the cards need more room, not only on a particular device model.

## 4. Use `SimpleGrid` for repeated cards

When every cell should use the same column pattern, `SimpleGrid` is convenient:

```tsx
import { SimpleGrid } from "@chakra-ui/react";

function CourseGrid() {
  return (
    <SimpleGrid columns={{ base: 1, md: 2, xl: 3 }} gap="6">
      <CourseCard title="React basics" />
      <CourseCard title="Layout practice" />
      <CourseCard title="Accessible forms" />
    </SimpleGrid>
  );
}
```

`columns` states how many equal columns to create. Responsive values keep the layout adaptable.

## 5. Let cards have a useful minimum width

A grid can automatically fit as many columns as the available width supports. A CSS `minmax` expression gives each card a minimum size while letting it grow:

```tsx
<Grid templateColumns="repeat(auto-fit, minmax(15rem, 1fr))" gap="5">
  {courses.map((course) => (
    <CourseCard key={course.id} title={course.title} />
  ))}
</Grid>
```

`auto-fit` places as many columns as can fit. `minmax(15rem, 1fr)` keeps each column at least `15rem` wide when possible and lets columns share extra room. The parent still needs enough available width, so use a responsive page container.

## 6. Make a dashboard layout

Grid can create areas with a main column and a sidebar:

```tsx
import { Grid, GridItem } from "@chakra-ui/react";

function DashboardLayout() {
  return (
    <Grid
      templateColumns={{ base: "1fr", lg: "2fr 1fr" }}
      gap="6"
      maxW="6xl"
      mx="auto"
      p="6"
    >
      <GridItem as="main" minW="0">Course activity</GridItem>
      <GridItem as="aside">Upcoming reminders</GridItem>
    </Grid>
  );
}
```

The layout becomes a single column on narrow screens and two columns on larger screens. `minW="0"` can help a grid child shrink when it contains long text or wide content.

## 7. Control spans

A grid item can span more than one track:

```tsx
<Grid templateColumns="repeat(3, 1fr)" gap="4">
  <GridItem colSpan={{ base: 1, md: 2 }} p="4" bg="blue.50">
    Main activity
  </GridItem>
  <GridItem p="4" bg="orange.50">Reminder</GridItem>
</Grid>
```

At the base size, the item spans one column. At medium width, it spans two. Be careful that the span fits the number of defined columns at that breakpoint.

## 8. Page container plus card grid

```tsx
import { Box, Heading, SimpleGrid, Stack, Text } from "@chakra-ui/react";

const courses = [
  { id: "react", title: "React basics", detail: "Components and state" },
  { id: "layout", title: "Layout practice", detail: "Stacks and grids" },
  { id: "forms", title: "Accessible forms", detail: "Labels and validation" },
];

function CourseCard({ title, detail }: { title: string; detail: string }) {
  return (
    <Box p="5" borderWidth="1px" borderRadius="lg">
      <Stack gap="2">
        <Heading size="md">{title}</Heading>
        <Text color="gray.600">{detail}</Text>
      </Stack>
    </Box>
  );
}

export default function CourseLibrary() {
  return (
    <Stack as="main" w="full" maxW="6xl" mx="auto" p={{ base: "4", md: "8" }} gap="6">
      <Box>
        <Heading>Course library</Heading>
        <Text mt="2" color="gray.600">Pick a topic for your next practice session.</Text>
      </Box>
      <SimpleGrid columns={{ base: 1, sm: 2, lg: 3 }} gap="5">
        {courses.map((course) => <CourseCard key={course.id} {...course} />)}
      </SimpleGrid>
    </Stack>
  );
}
```

## Common mistakes

- **No maximum width:** long paragraphs stretch across a very wide monitor and become hard to read.
- **Too many mobile columns:** cards become narrow and their text wraps awkwardly.
- **Grid tracks wider than the screen:** add responsive columns and check long content.
- **Confusing `gap` and padding:** gap separates cells; padding is inside each cell.
- **Missing list keys:** data-driven cards need stable keys.
- **Using grid for every layout:** a one-dimensional row or column may be clearer with `Flex` or `Stack`.

## Exercises with answers

### Exercise 1: Center a content area

Which combination makes a full-width section centered with a maximum width?

**Answer:** `w="full" maxW="5xl" mx="auto"`.

### Exercise 2: Create three equal columns

Write the `templateColumns` value for three equal columns.

**Answer:** `templateColumns="repeat(3, 1fr)"`.

### Exercise 3: Make a mobile-first card grid

Use one column at base and two columns at `md`.

**Answer:** `<SimpleGrid columns={{ base: 1, md: 2 }} gap="4">...</SimpleGrid>`.

### Exercise 4: Explain `minmax`

What does `minmax(15rem, 1fr)` mean for a grid track?

**Answer:** It asks the track to be at least `15rem` when possible and allows it to grow to a share of available space.

### Exercise 5: Pick the layout tool

A toolbar has three items in a single row. Is a simple grid or Flex likely clearer?

**Answer:** Flex is often clearer for a one-dimensional row. Grid is useful when both rows and columns or explicit tracks matter.

## Coding challenge: Build a responsive course catalog

Create a centered page with a heading and at least four cards. Use one column on small screens, two columns at medium size, and three on wide screens. The complete core solution:

```tsx
<Stack as="main" maxW="6xl" mx="auto" p={{ base: "4", md: "8" }} gap="6">
  <Heading>Course catalog</Heading>
  <SimpleGrid columns={{ base: 1, md: 2, xl: 3 }} gap="5">
    {courses.map((course) => (
      <CourseCard key={course.id} title={course.title} detail={course.detail} />
    ))}
  </SimpleGrid>
</Stack>
```

Define `courses` as objects with unique IDs, titles, and details. Check the page at narrow and wide widths, and confirm that every card stays inside the centered container.

## Key takeaways

- Containers control readable width and page alignment.
- Grid is useful for two-dimensional patterns and repeated card collections.
- `SimpleGrid` is convenient for equal repeated columns.
- Responsive columns keep cards usable on smaller screens.
- Use `Flex` or `Stack` when a one-dimensional layout expresses the design more clearly.
