# Chapter 037 - Control Component State and Interactions

## What you will learn

Interactive components respond to user actions. State stores values that change, and event handlers describe what to do when someone clicks, types, selects, or submits. This chapter connects React state to Chakra components and explains how to keep state ownership clear.

## 1. State drives the interface

```tsx
import { useState } from "react";
import { Button, Text } from "@chakra-ui/react";

function CompletedCounter() {
  const [completed, setCompleted] = useState(0);

  return (
    <>
      <Text>Lessons completed: {completed}</Text>
      <Button onClick={() => setCompleted((value) => value + 1)}>
        Mark one complete
      </Button>
    </>
  );
}
```

When the button is clicked, the setter updates React state. React renders again with the new value. Use a functional update when the next value depends on the current value.

## 2. Handle toggle interactions

```tsx
function RevealAnswer() {
  const [open, setOpen] = useState(false);

  return (
    <Stack gap="3">
      <Button onClick={() => setOpen((value) => !value)}>
        {open ? "Hide answer" : "Show answer"}
      </Button>
      {open && <Text>The answer is 42.</Text>}
    </Stack>
  );
}
```

The button label tells the user what will happen next. For complex disclosure patterns, prefer a component such as Accordion or Collapsible, which provides the expected semantics and keyboard behavior.

## 3. Controlled and uncontrolled components

An uncontrolled component manages its own selection from an initial value:

```tsx
<Tabs.Root defaultValue="overview">...</Tabs.Root>
```

A controlled component receives the current value and a callback from its owner:

```tsx
function CourseTabs() {
  const [tab, setTab] = useState("overview");
  return (
    <Tabs.Root value={tab} onValueChange={(details) => setTab(details.value)}>
      {/* triggers and panels */}
    </Tabs.Root>
  );
}
```

Use uncontrolled mode for a simple isolated interaction. Use controlled mode when the parent needs to synchronize the selection with other state, the URL, or external data.

## 4. Lift state to the shared owner

When siblings need the same value, store it in their closest shared parent and pass it down:

```tsx
function SearchBox({ query, onQueryChange }: {
  query: string;
  onQueryChange: (value: string) => void;
}) {
  return (
    <Field.Root>
      <Field.Label>Search lessons</Field.Label>
      <Input value={query} onChange={(event) => onQueryChange(event.target.value)} />
    </Field.Root>
  );
}

function SearchResults({ query }: { query: string }) {
  return <Text>Results for: {query || "all lessons"}</Text>;
}

function LessonSearch() {
  const [query, setQuery] = useState("");
  return (
    <Stack gap="4">
      <SearchBox query={query} onQueryChange={setQuery} />
      <SearchResults query={query} />
    </Stack>
  );
}
```

Both children display the same source of truth, so they stay synchronized.

## 5. Store the minimum necessary state

Avoid storing a value that can be calculated from another state value:

```tsx
const [completed, setCompleted] = useState(3);
const total = 8;
const percent = (completed / total) * 100;
```

The percentage is derived from `completed` and `total`. Keeping a separate `percent` state risks the two values becoming inconsistent.

For a filtered list, store the search query and derive the visible results:

```tsx
const visibleCourses = courses.filter((course) =>
  course.title.toLowerCase().includes(query.toLowerCase()),
);
```

## 6. Handle form state

```tsx
function CourseNameField() {
  const [name, setName] = useState("");
  const tooShort = name.length > 0 && name.trim().length < 3;

  return (
    <Field.Root invalid={tooShort}>
      <Field.Label>Course name</Field.Label>
      <Input value={name} onChange={(event) => setName(event.target.value)} />
      {tooShort && <Field.ErrorText>Enter at least three characters.</Field.ErrorText>}
      <Text>{name.length} characters</Text>
    </Field.Root>
  );
}
```

The input value and validation output are connected. For more complex forms, use a deliberate touched/submitted state to avoid showing errors before the user has had a chance to enter information.

## 7. Avoid mutating state

When state contains an array or object, create a new value rather than changing the existing one directly:

```tsx
const [selected, setSelected] = useState<string[]>([]);

function addTopic(topic: string) {
  setSelected((current) => current.includes(topic) ? current : [...current, topic]);
}

function removeTopic(topic: string) {
  setSelected((current) => current.filter((item) => item !== topic));
}
```

Creating a new array lets React detect the update predictably.

## 8. Common mistakes

- **Updating state with a stale value:** use a functional update when the next value depends on the previous one.
- **Duplicating derived state:** calculate values from their source when rendering.
- **Mutating arrays or objects:** create a new value.
- **Using controlled and default props together:** choose one mode for a component.
- **Putting all state in the page root:** keep it near the components that need it unless siblings must share it.
- **Button handler is called during render:** pass a callback such as `onClick={handleClick}`.

## Exercises with answers

### Exercise 1: Update a count

What form is safer when increasing a count based on its previous value?

**Answer:** `setCount((current) => current + 1)`.

### Exercise 2: Derived or stored?

Should a progress percentage that is always computed from completed and total counts be stored separately?

**Answer:** No. Derive it during render to avoid inconsistent state.

### Exercise 3: Share search input

Two sibling components need the same search query. Where should the state live?

**Answer:** In their nearest shared parent, which passes the value and change callback to each child.

### Exercise 4: Avoid mutation

How do you add `"forms"` to an array state without mutating it?

**Answer:** `setTopics((current) => [...current, "forms"])`.

### Exercise 5: Choose a mode

A small isolated tab group does not affect anything else. Which configuration is simple?

**Answer:** Use `defaultValue` for uncontrolled state. Use controlled state if the parent needs to synchronize it.

## Coding challenge: Build a controlled topic filter

Create a search input and a filtered list of topics, sharing query state in the parent. Solution:

```tsx
function TopicFilter({ topics }: { topics: string[] }) {
  const [query, setQuery] = useState("");
  const visible = topics.filter((topic) => topic.toLowerCase().includes(query.toLowerCase()));

  return (
    <Stack gap="4">
      <Field.Root>
        <Field.Label>Filter topics</Field.Label>
        <Input value={query} onChange={(event) => setQuery(event.target.value)} />
      </Field.Root>
      <List.Root as="ul">
        {visible.map((topic) => <List.Item key={topic}>{topic}</List.Item>)}
      </List.Root>
      {visible.length === 0 && <Text>No topics match that search.</Text>}
    </Stack>
  );
}
```

Import `useState`, `Stack`, `Field`, `Input`, `List`, and `Text`. Test an empty query, a partial match, different letter cases, and a query with no results.

## Key takeaways

- State stores changing information and event handlers update it.
- Controlled components let a parent own and synchronize a value.
- Lift state only when multiple parts need the same source of truth.
- Derive values rather than storing duplicate state.
- Use immutable updates for arrays and objects.
