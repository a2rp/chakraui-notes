# Chapter 019 - Compose and Reuse Interface Components

## What you will learn

Reusable components make repeated interfaces consistent and easier to update. This chapter covers when to extract a component, how to type its props, how to pass nested content with `children`, and how to keep display and behavior focused.

## 1. Find a useful component boundary

Extract a component when a pattern repeats, has a clear purpose, contains behavior of its own, or makes a parent page easier to read. Avoid creating components for every tiny group if the name does not clarify the code.

A course card can keep the shared structure while its data changes:

```tsx
import { Box, Heading, Text } from "@chakra-ui/react";

type CourseCardProps = {
  title: string;
  summary: string;
  minutes: number;
};

function CourseCard({ title, summary, minutes }: CourseCardProps) {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Heading as="h2" size="md">{title}</Heading>
      <Text mt="2">{summary}</Text>
      <Text mt="4" fontSize="sm">{minutes} minutes</Text>
    </Box>
  );
}
```

The component receives information through props. TypeScript makes required fields clear and catches values with the wrong type.

## 2. Render components from data

```tsx
const courses = [
  { id: "layout", title: "Layout", summary: "Arrange a page.", minutes: 20 },
  { id: "forms", title: "Forms", summary: "Collect user input.", minutes: 30 },
];

function CourseList() {
  return (
    <Stack gap="4">
      {courses.map((course) => (
        <CourseCard key={course.id} {...course} />
      ))}
    </Stack>
  );
}
```

A stable key helps React match each item as the data changes. If spreading the object makes it unclear what is passed, list each prop explicitly.

## 3. Compose content with children

A wrapper can style different content without knowing its details:

```tsx
import { Box } from "@chakra-ui/react";
import type { PropsWithChildren } from "react";

function Panel({ children }: PropsWithChildren) {
  return <Box p="5" borderWidth="1px" borderRadius="lg">{children}</Box>;
}
```

Use it with varied content:

```tsx
<Panel>
  <Heading size="md">Weekly goal</Heading>
  <Text mt="2">Finish two lessons this week.</Text>
</Panel>
```

The `children` prop is the JSX between a component's opening and closing tags.

## 4. Optional props and variants

Give an optional prop a useful default:

```tsx
type NoticeProps = { tone?: "info" | "success" };

function Notice({ tone = "info" }: NoticeProps) {
  const palette = tone === "success" ? "green" : "blue";
  return <Box p="4" bg={`${palette}.50`} color={`${palette}.900`}>Notice text</Box>;
}
```

A union is better than separate booleans when choices are exclusive. A named `tone` makes the intent clearer than props such as `isBlue`, `isGreen`, and `isLarge`.

## 5. Pass actions down as callbacks

A child can report an event to its parent without owning the entire application behavior:

```tsx
type Lesson = { id: string; title: string; complete: boolean };

type LessonButtonProps = {
  lesson: Lesson;
  onOpen: (id: string) => void;
};

function LessonButton({ lesson, onOpen }: LessonButtonProps) {
  return (
    <Button onClick={() => onOpen(lesson.id)}>
      {lesson.complete ? "Review" : "Open"} {lesson.title}
    </Button>
  );
}
```

The parent decides what opening a lesson means. The child simply displays its data and calls the callback when selected.

## 6. Keep responsibilities small

A component is easier to reuse when it has one main job:

- a row displays a lesson and emits an open event
- a page owns the selected lesson
- a data layer loads lesson records

Avoid components with many unrelated props and deeply nested conditions. When a reusable unit becomes difficult to configure, simplify its interface or split it into smaller pieces.

## Exercises with answers

### Exercise 1: Reuse a repeated pattern

A course card appears many times with different titles. What belongs in props?

**Answer:** The changing title and any other changing data such as description or duration. The shared structure remains in the component.

### Exercise 2: Find nested content

What prop receives JSX placed between `<Panel>` and `</Panel>`?

**Answer:** `children`.

### Exercise 3: Choose a type

A lesson duration represents a count of minutes. What TypeScript type should it use?

**Answer:** `number`.

### Exercise 4: Keep the component reusable

A row must tell the page that a lesson was selected. What should the page pass into it?

**Answer:** A callback prop such as `onOpen`, which the row invokes with the lesson ID.

### Exercise 5: Use a union

A notice can be info, success, or warning. What is a clear type?

**Answer:** `type Tone = "info" | "success" | "warning";` and `tone?: Tone`.

## Coding challenge: Create a reusable lesson list

This solution defines typed lessons, a reusable row, and a parent list that passes a callback:

```tsx
type Lesson = { id: string; title: string; minutes: number; done: boolean };

type LessonRowProps = { lesson: Lesson; onOpen: (id: string) => void };

function LessonRow({ lesson, onOpen }: LessonRowProps) {
  return (
    <Flex as="article" align="center" justify="space-between" gap="4" p="4" borderWidth="1px" borderRadius="md">
      <Box minW="0">
        <Heading size="sm">{lesson.title}</Heading>
        <Text>{lesson.minutes} minutes</Text>
      </Box>
      <Button onClick={() => onOpen(lesson.id)}>{lesson.done ? "Review" : "Open"}</Button>
    </Flex>
  );
}

function LessonList({ lessons, onOpen }: { lessons: Lesson[]; onOpen: (id: string) => void }) {
  return <Stack gap="3">{lessons.map((lesson) => <LessonRow key={lesson.id} lesson={lesson} onOpen={onOpen} />)}</Stack>;
}
```

Import `Flex`, `Box`, `Heading`, `Text`, `Button`, and `Stack`. Pass an array of lesson objects and a function such as `function openLesson(id: string) { console.log(id); }` from the parent. Each row reports the ID; the parent owns the resulting action.

## Key takeaways

- Reuse components when a repeated pattern has a clear purpose.
- Props describe changing inputs; `children` enables composition.
- Callbacks pass user actions from a child to its owner.
- Use stable keys for data-driven lists.
- Prefer a focused component interface over many unrelated options.
