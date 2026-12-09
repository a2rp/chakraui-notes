# Chapter 014 - Style Borders, Shadows, and Backgrounds

## What you will learn

Borders, shadows, and backgrounds help separate content and show depth. Used carefully, they make an interface easier to scan. Used everywhere, they create visual noise. This chapter covers common Chakra UI props, practical combinations, and ways to keep decoration purposeful.

## 1. Add a border

A border can outline a card, divide sections, or highlight one edge:

```tsx
import { Box, Text } from "@chakra-ui/react";

function BorderExamples() {
  return (
    <Box p="5" borderWidth="1px" borderColor="gray.200" borderRadius="md">
      <Text>A subtle outlined panel</Text>
    </Box>
  );
}
```

`borderWidth` sets thickness, `borderColor` chooses its color, and `borderRadius` rounds corners. Use a visible but not distracting border color.

To emphasize one side, use a side-specific prop:

```tsx
<Box ps="4" borderStartWidth="4px" borderColor="teal.600">
  A note with a leading accent border
</Box>
```

Logical border props such as `borderStartWidth` adapt to writing direction.

## 2. Choose border radius intentionally

```tsx
<Box borderRadius="sm">Slightly rounded</Box>
<Box borderRadius="lg">More rounded card</Box>
<Box borderRadius="full" w="12" h="12">Round shape</Box>
```

Use a consistent radius for components that serve similar roles. A full radius is often useful for a pill or avatar, while a moderate radius works for a card or input.

## 3. Add a shadow

A shadow can suggest that a surface sits above the background:

```tsx
<Box p="5" bg="white" borderRadius="lg" shadow="sm">
  A lightly elevated surface
</Box>
```

Use a small number of elevation levels. A shadow should help establish hierarchy, not be the only way to distinguish content. Borders and spacing can also separate surfaces.

## 4. Set background and foreground together

```tsx
<Box bg="blue.700" color="white" p="6" borderRadius="lg">
  <Text fontWeight="bold">Featured lesson</Text>
  <Text mt="2">Start with a short practical example.</Text>
</Box>
```

Check that every text color has adequate contrast against its background. Do not set a background without checking nested text, links, and icons.

## 5. Use a gradient sparingly

Chakra style props can accept background images such as gradients:

```tsx
<Box
  p="8"
  color="white"
  borderRadius="xl"
  bgGradient="to-r"
  gradientFrom="teal.600"
  gradientTo="blue.700"
>
  <Heading size="lg">Keep learning</Heading>
</Box>
```

A gradient works best for a small hero or decorative accent. Maintain contrast across the entire gradient, because text may overlap both lighter and darker portions.

## 6. Use a background image responsibly

```tsx
<Box
  minH="64"
  bgImage="url('/images/course-cover.jpg')"
  bgSize="cover"
  bgPosition="center"
  borderRadius="lg"
  p="6"
>
  <Heading color="white">Course overview</Heading>
</Box>
```

A background image is decorative and does not provide alternative text by itself. If the image carries important information, use an actual image element with descriptive alternative text instead. Verify text contrast on every important crop and viewport.

## 7. Combine border, background, and focus

Interactive elements need a clear focus indicator for keyboard users. Chakra components provide focus styles, but custom interactive surfaces must preserve visible focus:

```tsx
import { Button } from "@chakra-ui/react";

function SaveAction() {
  return (
    <Button
      colorPalette="teal"
      variant="outline"
      _focusVisible={{ outline: "2px solid", outlineColor: "teal.600", outlineOffset: "2px" }}
    >
      Save progress
    </Button>
  );
}
```

Do not remove the browser or component focus outline without replacing it with a visible alternative. Test focus with the keyboard.

## 8. A card with layered surfaces

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function CourseCard() {
  return (
    <Box p="1" bg="teal.100" borderRadius="xl">
      <Stack p="5" bg="white" borderRadius="lg" shadow="sm" gap="3">
        <Text color="teal.700" fontWeight="bold">BEGINNER</Text>
        <Heading size="md">Build a first interface</Heading>
        <Text color="gray.700">Practice structure, spacing, and a clear action.</Text>
      </Stack>
    </Box>
  );
}
```

The outer color forms a small accent edge. The inner surface holds readable content. Use layered surfaces only if they add useful hierarchy.

## 9. Common visual styling mistakes

- **Shadow on every element:** too much elevation makes the page feel cluttered.
- **Color contrast that changes across a gradient:** check the whole surface.
- **Using a background image for meaningful content:** use an image element with alternative text.
- **Removing focus styling:** keep a clear keyboard focus state.
- **Relying on borders alone:** add headings, spacing, or labels to clarify groups.
- **Mixing many corner radii:** use a consistent system.

## Exercises with answers

### Exercise 1: Create a subtle card

Name three props that create a simple outlined card with rounded corners.

**Answer:** `borderWidth="1px"`, `borderColor="gray.200"`, and `borderRadius="lg"`. Add padding separately for inner space.

### Exercise 2: Emphasize one edge

Which logical prop creates a thicker start-side border?

**Answer:** `borderStartWidth`, paired with `borderStartColor` or the general `borderColor` as appropriate.

### Exercise 3: Explain the role of a shadow

Should a shadow be the only clue that a card is interactive?

**Answer:** No. Use a real button or link, clear text, hover/focus feedback, and appropriate semantics. A shadow is only a visual treatment.

### Exercise 4: Handle meaningful image content

A photo explains a process step. Should it be a CSS background image or an image element with alternative text?

**Answer:** Use an image element with suitable alternative text because the image communicates information.

### Exercise 5: Keyboard focus

What must remain visible when styling a button's focus state?

**Answer:** A clear focus indicator. If a default outline is changed, replace it with a visible alternative.

## Coding challenge: Build a featured lesson panel

Create a panel with an accent border, readable content, one action, and a visible focus style. A complete solution:

```tsx
import { Box, Button, Heading, Stack, Text } from "@chakra-ui/react";

function FeaturedLesson() {
  return (
    <Box p="1" bg="teal.100" borderRadius="xl">
      <Stack p="6" bg="white" borderWidth="1px" borderColor="gray.200" borderRadius="lg" shadow="sm" gap="3">
        <Text color="teal.700" fontWeight="bold">FEATURED</Text>
        <Heading size="md">Create your first layout</Heading>
        <Text color="gray.700">Learn to arrange content with a reusable stack.</Text>
        <Button
          colorPalette="teal"
          alignSelf="start"
          _focusVisible={{ outline: "2px solid", outlineColor: "teal.700", outlineOffset: "2px" }}
        >
          Start lesson
        </Button>
      </Stack>
    </Box>
  );
}
```

Use a keyboard to reach the button and check that its focus is visible. Inspect the text against each background to ensure it remains readable.

## Key takeaways

- Borders and radius define edges and grouping.
- Shadows can suggest elevation but should be used sparingly.
- Foreground and background colors must remain readable together.
- Background images are decorative unless their meaning is also provided accessibly.
- Interactive controls must keep visible keyboard focus.
