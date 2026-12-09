# Chapter 015 - Build Mobile-First Responsive Layouts

## What you will learn

Responsive design helps the same interface work on phones, tablets, laptops, and wide monitors. A mobile-first layout begins with the narrow screen, then adds changes as more room becomes available. Chakra UI style props can take responsive values so a component adapts without duplicating the entire page.

## 1. Start with a narrow screen

A phone has less horizontal space and often uses touch. Begin by asking whether a page can be read and used in one column:

```tsx
import { Stack, Heading, Text } from "@chakra-ui/react";

function Intro() {
  return (
    <Stack w="full" px="4" py="6" gap="4">
      <Heading>Learning dashboard</Heading>
      <Text>Continue your course or review a finished lesson.</Text>
    </Stack>
  );
}
```

The base styles apply first. They should already give a useful result on a small screen.

## 2. Add breakpoint changes only where useful

A responsive value can specify a base style and a change for a larger breakpoint:

```tsx
<Stack direction={{ base: "column", md: "row" }} gap="4">
  <Box flex="1">Course list</Box>
  <Box flex="1">Progress summary</Box>
</Stack>
```

On narrow screens, the two regions stack vertically. At `md`, they sit beside each other. This is a mobile-first pattern because the first value is the narrow layout.

## 3. Change grid columns

```tsx
<SimpleGrid columns={{ base: 1, sm: 2, lg: 3 }} gap="5">
  {courses.map((course) => <CourseCard key={course.id} {...course} />)}
</SimpleGrid>
```

The grid starts with one column and adds columns as space permits. If card text becomes cramped, keep fewer columns for longer. The right breakpoint depends on the minimum useful card width and surrounding padding.

## 4. Use responsive values for text and spacing

```tsx
<Stack p={{ base: "4", md: "8" }} gap={{ base: "4", lg: "6" }}>
  <Heading fontSize={{ base: "2xl", md: "4xl" }}>A flexible page title</Heading>
  <Text fontSize={{ base: "md", md: "lg" }}>Supporting explanation</Text>
</Stack>
```

Responsive props can change padding, margin, width, font size, alignment, and many other style properties. Avoid changing every property at every breakpoint. Add a breakpoint only when the current layout no longer serves its purpose.

## 5. Avoid horizontal overflow

Common causes include a fixed wide element, long unbroken text, oversized images, and a flex row that cannot wrap. Use flexible widths and `minW="0"` for grid or flex children that need to shrink:

```tsx
<Flex gap="4" align="center">
  <Box minW="0" flex="1">
    <Text overflowWrap="anywhere">A very long item identifier can wrap</Text>
  </Box>
  <Button flexShrink="0">Open</Button>
</Flex>
```

Use `wrap="wrap"` when a group should move onto a new line. Do not hide overflow as a first response, because that can conceal important content.

## 6. Account for touch and content order

On a phone, actions need enough space to tap accurately and should not be crowded. Keep them in a logical reading and keyboard order. If a desktop layout visually places a sidebar before the main content, make sure the DOM order still makes sense when the layout stacks on a phone.

```tsx
<Stack direction={{ base: "column", lg: "row" }} align="stretch" gap="6">
  <Box as="main" flex="2">Main article</Box>
  <Box as="aside" flex="1">Related tips</Box>
</Stack>
```

Here, the main article comes first in the document and therefore remains first on a stacked mobile layout.

## 7. Use responsive hide/show carefully

Sometimes a secondary decoration can be hidden at a narrow size:

```tsx
<Box display={{ base: "none", md: "block" }} aria-hidden="true">
  Decorative pattern
</Box>
```

Do not hide the only label, navigation route, or important information. If content must be reorganized, prefer a responsive layout that still presents it.

## 8. Test at more than two widths

Do not check only one phone and one desktop size. Resize the browser or use responsive inspection to look for awkward in-between widths. Check:

- no horizontal scrolling on the page
- text wraps without covering controls
- cards keep a readable minimum width
- buttons remain visible and usable
- order still makes sense
- images scale without distortion

## 9. Complete responsive example

```tsx
import { Box, Button, Heading, SimpleGrid, Stack, Text } from "@chakra-ui/react";

const topics = ["Components", "Layout", "Forms", "Accessibility"];

export default function ResponsivePage() {
  return (
    <Stack as="main" w="full" maxW="6xl" mx="auto" p={{ base: "4", md: "8" }} gap={{ base: "6", md: "10" }}>
      <Stack direction={{ base: "column", md: "row" }} align={{ base: "stretch", md: "center" }} justify="space-between" gap="4">
        <Box minW="0">
          <Heading fontSize={{ base: "2xl", md: "4xl" }}>Study topics</Heading>
          <Text mt="2" color="gray.600">Choose a topic for your next practice session.</Text>
        </Box>
        <Button colorPalette="teal" alignSelf={{ base: "start", md: "auto" }}>Create plan</Button>
      </Stack>
      <SimpleGrid columns={{ base: 1, sm: 2, lg: 4 }} gap="4">
        {topics.map((topic) => (
          <Box key={topic} minW="0" p="5" borderWidth="1px" borderRadius="lg">
            <Text fontWeight="semibold">{topic}</Text>
          </Box>
        ))}
      </SimpleGrid>
    </Stack>
  );
}
```

## Common mistakes

- **Starting with desktop and squeezing it down:** redesign the base layout for narrow screens.
- **Adding breakpoints for device names:** use them where the content needs a layout change.
- **Too many breakpoint overrides:** keep styles simple and add only necessary changes.
- **Fixed widths:** use flexible width plus a maximum.
- **Hiding important actions:** keep the functionality available at every size.
- **Testing only at breakpoint values:** check just before and after them too.

## Exercises with answers

### Exercise 1: Explain mobile-first

What does a mobile-first responsive value provide first?

**Answer:** A useful base style for the narrow screen, followed by larger-screen changes where needed.

### Exercise 2: Stack then row

Write a direction that is a column at base and a row at `lg`.

**Answer:** `direction={{ base: "column", lg: "row" }}`.

### Exercise 3: Fix the card grid

A three-column grid is too narrow on a phone. What is a better starting configuration?

**Answer:** Use `columns={{ base: 1, md: 2, lg: 3 }}` or another progression based on the card's minimum useful width.

### Exercise 4: Find an overflow cause

A button row becomes wider than its container. Name two fixes to consider.

**Answer:** Allow the row to wrap with `wrap="wrap"`, or switch to a column at a narrower breakpoint. Also inspect fixed widths and long text.

### Exercise 5: Decide whether to hide content

Should the only “Submit” button be hidden on a phone to save space?

**Answer:** No. Keep essential actions available and adapt the layout instead.

## Coding challenge: Responsive study overview

Build a responsive page with a heading, action button, and four topic cards. Start as a vertical layout, change the heading row at a medium width, and add columns gradually. The solution in Section 9 meets the challenge. Verify it at narrow, medium, and wide widths, and make sure no topic or action disappears.

## Key takeaways

- Design a useful narrow-screen base first.
- Change layout direction and grid columns where the content needs it.
- Avoid fixed widths and inspect long text and large media.
- Keep content order logical and essential actions visible.
- Test several viewport widths, including widths between breakpoints.
