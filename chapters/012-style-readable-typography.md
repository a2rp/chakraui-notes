# Chapter 012 - Style Readable Typography

## What you will learn

Typography is the way text looks and is organized. Clear text helps people scan a page, understand what matters, and complete a task. This chapter covers heading hierarchy, font size, weight, line height, width, alignment, and practical text examples using Chakra UI props.

## 1. Give text a clear hierarchy

A page title should be visually and semantically stronger than a section title. Body text should be comfortable to read, while small supporting labels should remain legible.

```tsx
import { Heading, Stack, Text } from "@chakra-ui/react";

function LessonIntro() {
  return (
    <Stack gap="3">
      <Text fontSize="sm" fontWeight="bold" color="teal.700">CHAPTER 12</Text>
      <Heading as="h1" size="2xl">Readable type makes learning easier</Heading>
      <Text fontSize="lg" color="gray.600">
        Use size and spacing to show how each idea relates to the next.
      </Text>
    </Stack>
  );
}
```

Keep one page-level `h1`. Use `h2` for major sections and `h3` for subsections under them. Choose the heading level based on document structure, not only the size you want.

## 2. Control size, weight, and line height

```tsx
<Text fontSize="md" fontWeight="normal" lineHeight="tall">
  Body copy should have enough space between lines to read comfortably.
</Text>
<Text fontSize="sm" fontWeight="medium">Supporting detail</Text>
<Heading size="lg" fontWeight="bold">Section heading</Heading>
```

- `fontSize` controls type size.
- `fontWeight` controls how heavy the letters appear.
- `lineHeight` controls vertical space between lines.

Use a consistent scale. Too many unrelated sizes and weights make a page feel noisy.

## 3. Keep paragraph lines comfortable

Very long lines make it easy to lose your place. Limit the width of long text:

```tsx
<Text maxW="prose" lineHeight="tall">
  A focused paragraph is easier to read when each line has a comfortable length.
</Text>
```

If the project system does not define a prose width token, choose a reasonable maximum width supported by your system, such as `maxW="65ch"`. The `ch` unit approximates the width of the current font's zero character and can be useful for text lines.

## 4. Align text with its purpose

```tsx
<Text textAlign="left">Instructions usually use left alignment.</Text>
<Text textAlign="center">A short empty-state message can be centered.</Text>
```

Long paragraphs are usually easiest to read left-aligned in left-to-right languages. Center alignment can work for a short title or a compact status message, but center-aligned long paragraphs are harder to scan.

## 5. Use color and weight carefully

Color and weight can draw attention, but body text still needs sufficient contrast against its background. Do not use a pale gray for essential instructions simply because it looks subtle.

```tsx
<Stack gap="2">
  <Text fontWeight="semibold">Submission status</Text>
  <Text color="gray.700">Your draft was saved at 10:30 AM.</Text>
  <Text color="red.700" fontWeight="medium">The title field needs attention.</Text>
</Stack>
```

The error message uses both meaningful text and a color cue. Color alone should not be the only way a status is communicated.

## 6. Truncate only when the full text is available

A single-line label can be shortened in a tight card:

```tsx
<Text overflow="hidden" textOverflow="ellipsis" whiteSpace="nowrap">
  An exceptionally long course title that would otherwise overflow
</Text>
```

Do not truncate a critical instruction or hide information without a way for a user to read it. For a title, consider allowing wrapping instead:

```tsx
<Heading size="md" whiteSpace="normal" overflowWrap="anywhere">
  A long title can wrap onto another line
</Heading>
```

## 7. Responsive typography

A title may need a smaller size on a phone:

```tsx
<Heading fontSize={{ base: "2xl", md: "4xl" }} lineHeight="short">
  Your learning dashboard
</Heading>
```

Adjust type only when it improves the reading experience. Check line wrapping at intermediate widths and avoid a heading that collides with nearby controls.

## 8. A readable article pattern

```tsx
import { Heading, Stack, Text } from "@chakra-ui/react";

function ArticleSection() {
  return (
    <Stack as="section" maxW="65ch" gap="4" aria-labelledby="article-title">
      <Heading id="article-title" as="h2" size="xl">
        Organize a clear explanation
      </Heading>
      <Text lineHeight="tall">
        Begin with the main idea. Follow it with a short explanation, then show an example.
        A reader can understand the concept before seeing several details at once.
      </Text>
      <Text lineHeight="tall">
        Use another paragraph when the next point has a different purpose. This gives the page
        a visible rhythm and helps people find the part they need to review.
      </Text>
    </Stack>
  );
}
```

## 9. Common typography mistakes

- **Choosing heading levels only for size:** use the correct semantic heading order and style its appearance separately.
- **Using too many sizes:** choose a small, repeatable type scale.
- **Making secondary text too faint:** supporting content must remain readable.
- **Setting a huge line length:** constrain long-form text.
- **Centering every paragraph:** reserve center alignment for short content that benefits from it.
- **Truncating important text:** make sure the full content is available elsewhere or allow wrapping.
- **Using all caps for long text:** uppercase is best for short labels, not paragraphs.

## Exercises with answers

### Exercise 1: Choose a heading level

A page has one main title and two major sections. Which heading levels should you use?

**Answer:** Use one `h1` for the page title and `h2` for each major section.

### Exercise 2: Improve paragraph readability

What can you change if a paragraph line is too wide on a large screen?

**Answer:** Add a maximum width, for example `maxW="65ch"`, and use a comfortable line height.

### Exercise 3: Make a responsive heading

Write a title that uses `2xl` at base and `4xl` at `md`.

**Answer:** `<Heading fontSize={{ base: "2xl", md: "4xl" }}>Title</Heading>`.

### Exercise 4: Choose alignment

Should a long set of instructions usually be centered or left-aligned?

**Answer:** Left-aligned text is usually easier to scan, especially in a left-to-right language.

### Exercise 5: Make the error understandable

Why is red color alone a weak error indicator?

**Answer:** Some people cannot distinguish the color, and the color does not explain the problem. Pair it with text such as “The email address is required.”

## Coding challenge: Create a readable lesson article

Build an article with a small chapter label, one heading, two paragraphs, and a highlighted tip. One complete solution:

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function LessonArticle() {
  return (
    <Stack as="article" maxW="65ch" gap="5">
      <Text fontSize="sm" fontWeight="bold" color="teal.700">CHAPTER 12</Text>
      <Heading as="h1" fontSize={{ base: "2xl", md: "4xl" }} lineHeight="short">
        Write for comfortable reading
      </Heading>
      <Text lineHeight="tall">
        Explain one idea at a time. A short paragraph gives the reader a clear place to pause.
      </Text>
      <Text lineHeight="tall">
        Add examples after the explanation so the reader can connect the words to a visible result.
      </Text>
      <Box p="4" borderStartWidth="4px" borderColor="teal.600" bg="teal.50">
        <Text><strong>Tip:</strong> Keep line length and contrast comfortable.</Text>
      </Box>
    </Stack>
  );
}
```

Check the heading order, mobile size, paragraph width, and tip contrast. The styling should support the content hierarchy rather than compete with it.

## Key takeaways

- Use semantic heading levels in a logical order.
- Keep body text readable through size, line height, and comfortable line width.
- Use color and weight as supporting cues, not substitutes for meaning.
- Let long important text wrap instead of truncating it.
- Adjust typography responsively when it improves readability.
