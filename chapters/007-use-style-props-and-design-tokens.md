# Chapter 007 - Use Style Props and Design Tokens

## What you will learn

Chakra UI lets you style components with props. A style prop maps to a CSS property, while a design token is a named value such as a shared spacing or color choice. Using tokens keeps an interface consistent and makes later design changes easier.

## 1. CSS declarations as component props

In regular CSS, you might write:

```css
.card {
  padding: 24px;
  background-color: white;
  border-radius: 12px;
}
```

With Chakra UI, many style choices are passed directly as props:

```tsx
import { Box } from "@chakra-ui/react";

function Card() {
  return (
    <Box p="6" bg="white" borderRadius="xl">
      I am inside a card.
    </Box>
  );
}
```

Here, `p` controls padding, `bg` controls background color, and `borderRadius` controls rounded corners. The JSX keeps the component's structure and its local styling together.

## 2. Common style prop groups

### Spacing

- `p` or `padding`: space on all four inner sides.
- `px`: horizontal padding.
- `py`: vertical padding.
- `pt`, `pe`, `pb`, `ps`: top, inline-end, bottom, and inline-start padding.
- `m`, `mx`, `my`, `mt`, `mb`: corresponding margin choices.
- `gap`: space between children in a layout component.

```tsx
<Box p="4" mt="6">One value on all sides</Box>
<Box px="5" py="3">Different horizontal and vertical padding</Box>
<Stack gap="4">...</Stack>
```

Use logical directions such as `ps` and `pe` when appropriate. They adapt better to writing direction than left and right values.

### Size and display

```tsx
<Box w="full" maxW="lg" minH="24">A flexible region</Box>
<Box display="flex" alignItems="center" justifyContent="space-between">
  <span>Course</span>
  <span>4 lessons</span>
</Box>
```

`w`, `h`, `minW`, `maxW`, `minH`, and `maxH` control dimensions. `display`, `alignItems`, and `justifyContent` control layout behavior.

### Text and color

```tsx
<Text fontSize="lg" fontWeight="semibold" lineHeight="short">
  A readable subtitle
</Text>
<Text color="teal.700">A highlighted note</Text>
```

Props such as `fontSize`, `fontWeight`, and `lineHeight` control text presentation. A color value such as `teal.700` refers to a palette value.

## 3. Tokens create a shared visual language

A token is a named value from the design system. For example, a spacing token can be used for both a card's padding and the space between sections. The same token name consistently maps to the system's configured value.

```tsx
<Stack gap="6">
  <Box p="6">First panel</Box>
  <Box p="6">Second panel</Box>
</Stack>
```

Using the same token gives the parts a consistent rhythm. If every section uses an arbitrary value such as `23px`, small differences accumulate and the design becomes harder to maintain.

Some props accept CSS lengths too:

```tsx
<Box maxW="48rem" p="24px">Custom measurements</Box>
```

Custom values are useful when you have a precise reason. Prefer shared scale values for common spacing, colors, and type sizes.

## 4. Understand token-like values and CSS values

These examples communicate different choices:

```tsx
<Box p="6">Uses a spacing scale value</Box>
<Box p="24px">Uses a specific CSS length</Box>
```

A shared token helps maintain consistency. A literal length can be appropriate for a constraint such as a particular maximum content width. Use the value form accepted by the relevant Chakra prop and current project configuration.

A color such as `teal.700` is easier to recognize as a palette choice than a raw color string scattered through the app:

```tsx
<Text color="teal.700">On track</Text>
```

When the same color communicates the same meaning across the interface, a semantic color token can later make light and dark themes easier to manage.

## 5. Style a reusable card

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

type LessonCardProps = {
  title: string;
  summary: string;
};

function LessonCard({ title, summary }: LessonCardProps) {
  return (
    <Box
      p="6"
      borderWidth="1px"
      borderColor="gray.200"
      borderRadius="xl"
      bg="white"
      shadow="sm"
    >
      <Stack gap="3">
        <Heading size="md">{title}</Heading>
        <Text color="gray.600">{summary}</Text>
      </Stack>
    </Box>
  );
}
```

The card accepts content through props and contains its own spacing and border style. The caller can reuse it with different text:

```tsx
<Stack gap="4">
  <LessonCard title="Spacing" summary="Use a consistent layout rhythm." />
  <LessonCard title="Typography" summary="Make text clear and comfortable to read." />
</Stack>
```

## 6. Responsive style props

Many style props can take responsive values. This lets the same component adapt its spacing, width, alignment, or typography.

```tsx
<Box
  w="full"
  maxW={{ base: "full", md: "2xl" }}
  p={{ base: "4", md: "8" }}
>
  Comfortable padding grows on larger screens.
</Box>
```

An array form can represent values in breakpoint order, but named objects are easier to read when you are learning:

```tsx
<Heading fontSize={{ base: "2xl", md: "4xl" }}>
  Responsive heading
</Heading>
```

Start with a useful base value for narrow screens, then add changes at larger breakpoints only when the layout needs them.

## 7. Conditional styling

A style can vary based on a prop or state. For example, a selected lesson can receive a different border:

```tsx
import { Box } from "@chakra-ui/react";

function LessonRow({ selected }: { selected: boolean }) {
  return (
    <Box
      p="4"
      borderWidth="1px"
      borderColor={selected ? "teal.600" : "gray.200"}
      bg={selected ? "teal.50" : "white"}
      borderRadius="md"
    >
      {selected ? "Current lesson" : "Choose lesson"}
    </Box>
  );
}
```

The `selected` value is a boolean prop. This keeps the visual result tied to the actual interface state.

## 8. Avoid confusing shorthand

Short props can be convenient but may be unfamiliar to a new reader. Start with readable names where the intent is unclear:

```tsx
<Box padding="4" marginTop="6">Easy to understand</Box>
```

Then use shorthands after you know the mapping:

```tsx
<Box p="4" mt="6">Compact version</Box>
```

Keep related styles grouped and avoid very long prop lines. Extract a component when the same collection of styles is repeated.

## Exercises with answers

### Exercise 1: Identify the prop purpose

What does `px="5"` control?

**Answer:** Horizontal padding, which means the inner space on the inline start and inline end sides.

### Exercise 2: Use one token consistently

Write two boxes with the same padding value and a stack with a gap using the same value.

**Answer:**

```tsx
<Stack gap="6">
  <Box p="6">First</Box>
  <Box p="6">Second</Box>
</Stack>
```

### Exercise 3: Make a heading responsive

Use a smaller heading on narrow screens and a larger heading from the medium breakpoint up.

**Answer:**

```tsx
<Heading fontSize={{ base: "2xl", md: "4xl" }}>Course overview</Heading>
```

### Exercise 4: Fix the alignment

A flex container should put one item at the start and another at the end. Which prop is missing?

```tsx
<Box display="flex" alignItems="center">
  <span>Tasks</span>
  <span>3 open</span>
</Box>
```

**Answer:** Add `justifyContent="space-between"`:

```tsx
<Box display="flex" alignItems="center" justifyContent="space-between">...</Box>
```

### Exercise 5: Token or literal?

You need a consistent gap used throughout an app. Should you use a shared spacing value or a custom `19px` value?

**Answer:** Use a shared spacing token when it fits the design. A literal should be reserved for a deliberate, documented measurement.

### Exercise 6: Connect style to state

A warning panel should use orange when `warning` is true and gray otherwise. What is one valid style expression?

**Answer:** `bg={warning ? "orange.50" : "gray.50"}`. Include warning text as well so color is not the only signal.

## Coding challenge: Create a responsive course card

Create a card with a title, description, estimated time, and a button. Use shared spacing values, a maximum width, readable text, and responsive padding. One solution:

```tsx
import { Box, Button, Heading, Stack, Text } from "@chakra-ui/react";

function CourseCard() {
  return (
    <Box
      w="full"
      maxW="lg"
      p={{ base: "4", md: "6" }}
      borderWidth="1px"
      borderColor="gray.200"
      borderRadius="xl"
      bg="white"
      shadow="sm"
    >
      <Stack gap="4">
        <Text color="teal.700" fontWeight="semibold">BEGINNER</Text>
        <Heading size="md">Interface foundations</Heading>
        <Text color="gray.600">Practice layout, spacing, and component styling.</Text>
        <Text fontSize="sm">Estimated time: 25 minutes</Text>
        <Button colorPalette="teal" alignSelf="start">View lessons</Button>
      </Stack>
    </Box>
  );
}
```

Check that the card fills a narrow container without overflowing, stays limited to `lg` width on a wider page, and uses the same spacing scale for its internal rhythm.

## Key takeaways

- Style props map common CSS choices to component props.
- Design tokens give repeated spacing, colors, and type sizes a consistent system.
- Responsive style props adapt a component at selected breakpoints.
- Props and state can determine styles, keeping appearance connected to meaning.
- Reuse a component when the same content structure and styling appear repeatedly.
