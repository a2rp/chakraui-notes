# Chapter 011 - Control Spacing, Sizing, and Display

## What you will learn

Good interfaces need room to breathe, clear dimensions, and predictable display behavior. Chakra UI exposes common CSS spacing, size, and display properties as component props. This chapter shows how to set them, make them responsive, and avoid layouts that overflow.

## 1. Margin and padding

Padding is space inside an element. Margin is space outside it. In Chakra UI, concise aliases are available:

```tsx
<Box p="4">Padding on every side</Box>
<Box px="6" py="3">Horizontal and vertical padding</Box>
<Box mt="5">Space above this element</Box>
<Box mx="auto">Automatic horizontal margins</Box>
```

Logical spacing props adapt to text direction:

```tsx
<Box ps="4" pe="4">Inline start and end padding</Box>
```

Use padding to separate content from its container edge. Use margin to position a component relative to neighboring content. For space between children, prefer `gap` on a layout parent.

## 2. Use a spacing scale

A design system includes a set of spacing values. Use repeated values for repeated patterns:

```tsx
<Stack gap="6">
  <Box p="6">First panel</Box>
  <Box p="6">Second panel</Box>
</Stack>
```

The exact mapping comes from the configured system. A shared token creates a consistent rhythm. Use custom CSS lengths only when a specific dimension is needed, not as a replacement for every spacing choice.

## 3. Set width and height

Useful size props include `w`, `h`, `minW`, `maxW`, `minH`, and `maxH`:

```tsx
<Box w="full" maxW="lg" minH="32" p="5">
  Flexible width with a height floor
</Box>
```

For page content, `w="full"` together with `maxW` is often safer than a fixed width:

```tsx
<Stack w="full" maxW="4xl" mx="auto" px="4">
  Page content
</Stack>
```

A fixed width can force horizontal scrolling on narrow screens. A maximum width gives room to grow without exceeding a readable limit.

## 4. Control display behavior

The CSS `display` property determines how an element participates in layout. Common values include `block`, `inline`, `inline-block`, `flex`, and `grid`.

```tsx
<Box display="block">Takes its own line</Box>
<Box display="inline-block" px="3">Fits beside text</Box>
<Box display="flex" alignItems="center" gap="3">Flex row</Box>
<Box display="grid" gridTemplateColumns="repeat(2, 1fr)" gap="3">Grid</Box>
```

Prefer `Stack`, `Flex`, `Grid`, or `SimpleGrid` when those components make the layout intent clearer. Direct `display` props are useful when you need a quick small layout or must control an existing component.

## 5. Hide and show responsively

You can make a component visible only at certain breakpoints by using responsive `display` values:

```tsx
<Box display={{ base: "none", md: "block" }}>
  Extra wide-screen information
</Box>
```

This element is hidden at the base size and displayed from the medium breakpoint up. Hiding content visually also removes it from the displayed interface. Do not hide essential instructions or actions on a small screen just to make a layout simpler.

A responsive alternative is often better than hiding:

```tsx
<Stack direction={{ base: "column", md: "row" }} gap="4">
  <Box>Details</Box>
  <Box>Summary</Box>
</Stack>
```

## 6. `boxSizing` and overflow

CSS sizing can be confusing when width and padding combine. `boxSizing="border-box"` includes padding and border within the declared width:

```tsx
<Box w="full" boxSizing="border-box" p="5" borderWidth="1px">
  The content stays within the available width.
</Box>
```

Overflow describes content that does not fit inside its box. A panel may scroll its own content, but adding overflow behavior should be intentional:

```tsx
<Box maxH="sm" overflowY="auto" borderWidth="1px" p="4">
  Long content can scroll inside this region.
</Box>
```

For a long unbroken word or code string, consider wrapping or horizontal scrolling for that specific content instead of letting the whole page become wider.

## 7. Responsive dimensions

Responsive objects let sizes vary by breakpoint:

```tsx
<Box
  w="full"
  maxW={{ base: "full", md: "2xl" }}
  p={{ base: "4", md: "8" }}
>
  A centered responsive panel
</Box>
```

Use the base value for the smallest layout, then add larger breakpoint values only where needed. Check the page between common device widths too, because a layout can look fine at two endpoints and still feel crowded between them.

## 8. A reusable page shell

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function PageShell() {
  return (
    <Stack
      as="main"
      w="full"
      maxW="5xl"
      mx="auto"
      px={{ base: "4", md: "8" }}
      py={{ base: "6", md: "10" }}
      gap="6"
    >
      <Box as="header">
        <Heading>Learning dashboard</Heading>
        <Text mt="2" color="gray.600">Your next steps are ready.</Text>
      </Box>
      <Box p={{ base: "4", md: "6" }} borderWidth="1px" borderRadius="lg">
        <Text>Continue with the responsive layout lesson.</Text>
      </Box>
    </Stack>
  );
}
```

The shell limits page width, centers content, changes padding at medium screens, and separates children with a consistent gap.

## 9. Common spacing and sizing mistakes

- **Using margin for every sibling:** a parent `gap` is easier to maintain.
- **Combining a fixed width with large padding:** the total rendered size may exceed the screen.
- **Setting only width and forgetting a maximum:** content can become excessively wide.
- **Using `display="none"` for essential small-screen content:** make the content responsive instead.
- **Adding overflow clipping to hide a layout bug:** fix the sizing or wrapping issue first.
- **Using arbitrary values everywhere:** shared tokens make the interface more consistent.

## Exercises with answers

### Exercise 1: Inside or outside space

Which prop adds space between the content and its own border?

**Answer:** Padding, for example `p="4"`.

### Exercise 2: Center a page section

Which props make a section full width, limited to `4xl`, and horizontally centered?

**Answer:** `w="full" maxW="4xl" mx="auto"`.

### Exercise 3: Space between children

What is the preferred property to create consistent space between children of a stack?

**Answer:** `gap`, such as `<Stack gap="4">...</Stack>`.

### Exercise 4: Find the mobile risk

Why can `w="900px"` create a problem on a phone?

**Answer:** The fixed width is larger than the viewport and can cause horizontal scrolling. Use `w="full"` and a suitable `maxW` instead.

### Exercise 5: Use responsive padding

Write padding with a smaller base value and a larger medium value.

**Answer:** `p={{ base: "4", md: "8" }}`.

## Coding challenge: Build a flexible content panel

Create a page shell and a content card with responsive padding, readable maximum width, and no fixed viewport-breaking width. One solution:

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function ContentPanel() {
  return (
    <Stack as="main" w="full" maxW="4xl" mx="auto" px={{ base: "4", md: "8" }} py="8" gap="6">
      <Heading>Weekly plan</Heading>
      <Box w="full" boxSizing="border-box" p={{ base: "4", md: "6" }} borderWidth="1px" borderRadius="lg">
        <Text>Practice one component, then review its behavior at a narrow width.</Text>
      </Box>
    </Stack>
  );
}
```

Inspect it at narrow and wide widths. The content should not force horizontal scrolling, and padding should feel comfortable on both.

## Key takeaways

- Padding is inside space, margin is outside space, and gap separates children.
- Use shared spacing values for consistent rhythm.
- Combine full width with a maximum width for flexible containers.
- Responsive dimensions adapt a component to available space.
- Hide essential content only when there is a clear accessible alternative.
