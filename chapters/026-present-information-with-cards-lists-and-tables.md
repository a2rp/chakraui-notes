# Chapter 026 - Present Information with Cards, Lists, and Tables

## What you will learn

Cards, lists, and tables organize information for different reading tasks. A card highlights one item, a list presents a sequence or collection, and a table compares records across shared columns. Choosing the right structure helps people find information quickly.

## 1. Use a card for a focused item

```tsx
import { Box, Heading, Stack, Text } from "@chakra-ui/react";

function CourseCard() {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Stack gap="2">
        <Heading as="h2" size="md">Accessible forms</Heading>
        <Text color="gray.600">Practice labels, errors, and field grouping.</Text>
        <Text fontSize="sm">6 lessons · 40 minutes</Text>
      </Stack>
    </Box>
  );
}
```

A card works well for a course preview or profile. If the information has many comparable fields, a table may be easier to scan.

## 2. Use a list for grouped items

```tsx
import { List } from "@chakra-ui/react";

function Objectives() {
  return (
    <List.Root as="ul">
      <List.Item>Use meaningful labels.</List.Item>
      <List.Item>Show helpful field errors.</List.Item>
      <List.Item>Check keyboard navigation.</List.Item>
    </List.Root>
  );
}
```

Use ordered lists for steps that must be performed in sequence and unordered lists when order does not matter.

## 3. Render a list from data

```tsx
const topics = [
  { id: "layout", label: "Layout" },
  { id: "forms", label: "Forms" },
  { id: "accessibility", label: "Accessibility" },
];

function TopicList() {
  return (
    <List.Root as="ul">
      {topics.map((topic) => <List.Item key={topic.id}>{topic.label}</List.Item>)}
    </List.Root>
  );
}
```

Use a stable key for each item. For interactive lists, use buttons or links inside each list item rather than making a generic item clickable without keyboard behavior.

## 4. Use a table to compare records

```tsx
import { Table } from "@chakra-ui/react";

const learners = [
  { id: "l1", name: "Asha", lessons: 5, status: "In progress" },
  { id: "l2", name: "Noah", lessons: 8, status: "Complete" },
];

function LearnerTable() {
  return (
    <Table.Root size="sm" striped>
      <Table.Caption>Course learner progress</Table.Caption>
      <Table.Header>
        <Table.Row>
          <Table.ColumnHeader>Learner</Table.ColumnHeader>
          <Table.ColumnHeader textAlign="end">Lessons</Table.ColumnHeader>
          <Table.ColumnHeader>Status</Table.ColumnHeader>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {learners.map((learner) => (
          <Table.Row key={learner.id}>
            <Table.Cell>{learner.name}</Table.Cell>
            <Table.Cell textAlign="end">{learner.lessons}</Table.Cell>
            <Table.Cell>{learner.status}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table.Root>
  );
}
```

The header identifies each column. `Table.Caption` gives the table a descriptive name. Use tables for related row and column data, not for page layout.

## 5. Make wide tables usable on small screens

A table with many columns may need horizontal scrolling. Put it inside a labeled scroll area or a container with overflow behavior:

```tsx
<Box overflowX="auto" maxW="full">
  <Table.Root minW="40rem">
    {/* table header and body */}
  </Table.Root>
</Box>
```

Make sure keyboard users can reach and scroll the container if necessary, and provide a visible indication that additional columns exist. For a small mobile experience, consider a card view or fewer columns rather than forcing every field into a narrow table.

## 6. Use a list or table?

- Use a **list** for related items that do not need comparison by multiple fields.
- Use a **table** when each row is a record and columns share clear headings.
- Use **cards** when each item needs a focused summary and action.

Do not put a simple bulleted list into a table with one column. Choose the structure that reflects how people compare or navigate the information.

## 7. Add empty and loading context

A table with no rows should explain why it is empty and what action is possible. A list that is loading should communicate progress. These states are covered in more detail later; the key is not to leave a blank region that looks broken.

## 8. Common mistakes

- **Using cards for dense comparison data:** a table may make differences easier to scan.
- **Using a table for layout:** use layout components instead.
- **Missing table headings:** provide a clear header for each data column.
- **No caption or accessible name:** describe what the table contains.
- **Unstable list keys:** use record IDs instead of indexes when data can change.
- **Too many columns on a phone:** reduce columns or provide a responsive alternative.

## Exercises with answers

### Exercise 1: Choose the structure

You need to show three unordered study tips. Which structure is suitable?

**Answer:** An unordered list.

### Exercise 2: Compare records

You need to compare each learner's name, completed lesson count, and status. Which structure is suitable?

**Answer:** A table with clear column headers.

### Exercise 3: Identify a table caption

What does a table caption help explain?

**Answer:** It gives the table a concise descriptive name or purpose.

### Exercise 4: Make a list key stable

What is preferable as a list key, a database ID or the current array index?

**Answer:** A stable record ID, especially if items may be inserted, deleted, or reordered.

### Exercise 5: Handle a wide mobile table

Name two ways to keep a wide table usable on a small screen.

**Answer:** Put it in a horizontally scrollable container with a clear cue, or provide a compact card layout with the most important information.

## Coding challenge: Build a course progress table

Create columns for course, lesson count, and state. Example solution:

```tsx
const courses = [
  { id: "react", title: "React Basics", lessons: 6, status: "In progress" },
  { id: "forms", title: "Accessible Forms", lessons: 4, status: "Planned" },
];

function CourseProgressTable() {
  return (
    <Table.Root size="sm">
      <Table.Caption>My course progress</Table.Caption>
      <Table.Header>
        <Table.Row>
          <Table.ColumnHeader>Course</Table.ColumnHeader>
          <Table.ColumnHeader>Lessons</Table.ColumnHeader>
          <Table.ColumnHeader>Status</Table.ColumnHeader>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {courses.map((course) => (
          <Table.Row key={course.id}>
            <Table.Cell>{course.title}</Table.Cell>
            <Table.Cell>{course.lessons}</Table.Cell>
            <Table.Cell>{course.status}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table.Root>
  );
}
```

Import `Table` from Chakra UI. Add more courses as objects with unique IDs. Verify that each column has a heading and that the caption makes sense without reading the surrounding page text.

## Key takeaways

- Cards summarize individual items, lists organize related items, and tables compare structured records.
- Use semantic list and table elements.
- Give tables meaningful headings and a caption.
- Use stable keys for repeated data.
- Plan a readable small-screen experience for wide tables.
