# Chapter 008 - Compose Content with Box and Semantic Elements

## What you will learn

A good interface has meaningful structure as well as visual style. This chapter shows how Chakra UI's `Box` acts as a flexible container, when to use semantic HTML elements, and how to combine both without turning every part of a page into a generic container.

## 1. What is a Box?

`Box` is a general-purpose Chakra component that renders a `div` by default. It accepts style props, so it is useful for grouping content or applying a small amount of layout styling.

```tsx
import { Box, Text } from "@chakra-ui/react";

function Note() {
  return (
    <Box p="4" borderWidth="1px" borderRadius="md">
      <Text>Remember to save your work.</Text>
    </Box>
  );
}
```

A `Box` does not automatically communicate whether its content is a navigation area, a page heading, or a form. The default `div` is generic. Use a semantic element when the content has a specific meaning.

## 2. Choose elements by meaning

Common structural elements include:

- `main`: the main content of the current page.
- `header`: introductory content for a page or section.
- `nav`: a group of navigation links.
- `section`: a thematic group of related content, usually with a heading.
- `article`: a self-contained item such as a lesson or news card.
- `aside`: related secondary content.
- `footer`: closing information for a page or section.

Chakra components support the `as` prop to select the rendered element:

```tsx
import { Box, Heading, Text } from "@chakra-ui/react";

function LessonArticle() {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Heading as="h2" size="md">Spacing basics</Heading>
      <Text mt="2">Learn how consistent space improves readability.</Text>
    </Box>
  );
}
```

The `Box` keeps its styling behavior but renders an `article`. Prefer `as="article"` when the content can stand on its own, not merely because it is convenient.

## 3. Use `as` for simple semantic structure

A simple page can use several semantic elements:

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function CoursePage() {
  return (
    <Stack as="main" maxW="3xl" mx="auto" p="6" gap="6">
      <Box as="header">
        <Text color="teal.700" fontWeight="bold">COURSE</Text>
        <Heading as="h1" size="2xl">Interface foundations</Heading>
      </Box>
      <Box as="section" aria-labelledby="overview-title">
        <Heading id="overview-title" as="h2" size="lg">Overview</Heading>
        <Text mt="2">Build confidence with small, reusable interface pieces.</Text>
      </Box>
      <Box as="aside" p="4" bg="blue.50" borderRadius="md">
        <Text>Tip: practice one concept before combining several.</Text>
      </Box>
    </Stack>
  );
}
```

There is one page-level `h1` in this example, followed by section headings. A screen reader user can navigate by heading, so maintain a logical heading order.

## 4. Use `Box` for visual grouping

A card is often a generic visual container around a meaningful article:

```tsx
import { Box, Heading, Text } from "@chakra-ui/react";

function LessonCard() {
  return (
    <Box p="5" bg="white" borderWidth="1px" borderRadius="lg" shadow="sm">
      <Box as="article">
        <Heading as="h2" size="md">Create a layout</Heading>
        <Text mt="2" color="gray.600">Arrange content with a simple stack.</Text>
      </Box>
    </Box>
  );
}
```

The outer `Box` handles appearance. The inner `article` communicates the content's meaning. If there is no need to separate the styling container from the semantic content, make the `Box` itself an article.

## 5. Use native controls for their behavior

A generic box should not replace a real button or link. Native elements provide keyboard behavior and accessibility that a generic `div` does not provide automatically.

```tsx
import { Button, Link } from "@chakra-ui/react";

function Actions() {
  return (
    <>
      <Button onClick={() => console.log("Saved")}>Save changes</Button>
      <Link href="/lessons">View lessons</Link>
    </>
  );
}
```

A button performs an action. A link navigates to another location. If you make a `Box` clickable, you must manually recreate focus, keyboard activation, and accessibility semantics, so choose the correct control instead.

## 6. Semantic HTML helps every learner

Structure supports keyboard use, assistive technology, browser tools, and maintainers reading the code. A heading should be a heading, a list should be a list, and navigation should be inside a navigation region.

```tsx
import { Box, Link, Stack } from "@chakra-ui/react";

function SiteHeader() {
  return (
    <Box as="header" borderBottomWidth="1px" p="4">
      <Stack as="nav" direction="row" gap="4" aria-label="Main navigation">
        <Link href="/">Home</Link>
        <Link href="/courses">Courses</Link>
        <Link href="/about">About</Link>
      </Stack>
    </Box>
  );
}
```

The accessible name `Main navigation` distinguishes this navigation region if a page has more than one.

## 7. Avoid overusing `Box`

This is visually possible but structurally weak:

```tsx
<Box onClick={openCourse}>Open course</Box>
```

It looks like an action but is not a button by default. Prefer:

```tsx
<Button onClick={openCourse}>Open course</Button>
```

Similarly, do not use `Box` where a `Heading`, `Text`, `List`, or `Link` communicates the correct role. Use `Box` for grouping and styling when a more specific component is not a better fit.

## Exercises with answers

### Exercise 1: Select the semantic region

Which element should wrap the main unique content of a page?

**Answer:** `main`, for example `Stack as="main"`.

### Exercise 2: Choose a card element

A lesson preview has a title and description and can be understood independently from the page. Which semantic element is suitable?

**Answer:** `article`, such as `<Box as="article">...</Box>`.

### Exercise 3: Fix a clickable box

The interface says this is an action. What is a better component?

```tsx
<Box onClick={submitForm}>Submit</Box>
```

**Answer:** Use a button:

```tsx
<Button onClick={submitForm}>Submit</Button>
```

### Exercise 4: Add a navigation name

How can a navigation group get a helpful accessible name?

**Answer:** Add an `aria-label`, such as `<Stack as="nav" aria-label="Course navigation">...</Stack>`.

### Exercise 5: Heading order

A page title is an `h1`. Should the next section title usually be an `h2` or an `h4`?

**Answer:** Use `h2` because it is the next logical level in the outline.

## Coding challenge: Build a semantic course summary

Create a main region with a page header, an article card, and a related tip aside. One complete solution:

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

export default function CourseSummary() {
  return (
    <Stack as="main" maxW="2xl" mx="auto" p="6" gap="6">
      <Box as="header">
        <Text>LEARNING PATH</Text>
        <Heading as="h1">Web interface basics</Heading>
      </Box>
      <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
        <Heading as="h2" size="md">Build a clear page</Heading>
        <Text mt="2">Use headings, sections, and an intentional action.</Text>
      </Box>
      <Box as="aside" p="4" bg="teal.50" borderRadius="md">
        <Text>Tip: give each page one clear primary goal.</Text>
      </Box>
    </Stack>
  );
}
```

Check that the page has a single `h1`, a section-level `h2`, a main region, and an article whose content can stand on its own.

## Key takeaways

- `Box` is a flexible styleable container, generic by default.
- Use `as` when a more meaningful HTML element describes the content.
- Use real buttons and links for actions and navigation.
- Headings and landmarks create a structure that people and tools can navigate.
- Avoid adding semantic roles to elements when a native element already provides the behavior.
