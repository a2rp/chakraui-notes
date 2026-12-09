# Chapter 027 - Show Loading, Empty, and Progress States

## What you will learn

A page does not only have a successful content state. It can be loading, empty, complete, or unable to load. Clear feedback prevents people from mistaking a temporary wait or an empty result for a broken interface.

## 1. Show a loading indicator

Use a spinner for a short operation where the user must wait:

```tsx
import { Spinner, Stack, Text } from "@chakra-ui/react";

function LoadingMessage() {
  return (
    <Stack align="center" gap="3" role="status" aria-live="polite">
      <Spinner color="teal.600" />
      <Text>Loading your courses...</Text>
    </Stack>
  );
}
```

A spinner alone gives little information. Pair it with text when the operation's meaning is not obvious. Avoid announcing frequent changing updates that overwhelm assistive technology.

## 2. Use skeletons for predictable content shapes

A skeleton placeholder can show where content will appear:

```tsx
import { Skeleton, Stack } from "@chakra-ui/react";

function CourseCardSkeleton() {
  return (
    <Stack p="5" borderWidth="1px" borderRadius="lg" gap="3" aria-label="Loading course">
      <Skeleton height="5" width="40%" />
      <Skeleton height="4" />
      <Skeleton height="4" width="70%" />
    </Stack>
  );
}
```

Skeletons are helpful when the final content has a known shape. Add a status description when a screen reader user needs to know that content is loading.

## 3. Show progress for a measurable task

A progress bar communicates an amount completed toward a known total:

```tsx
import { Progress, Stack, Text } from "@chakra-ui/react";

function CourseProgress() {
  const completed = 3;
  const total = 8;
  const value = (completed / total) * 100;

  return (
    <Stack gap="2">
      <Text>{completed} of {total} lessons complete</Text>
      <Progress.Root value={value} max={100} colorPalette="teal">
        <Progress.Track>
          <Progress.Range />
        </Progress.Track>
      </Progress.Root>
    </Stack>
  );
}
```

The text gives an exact value. The bar provides a visual summary. If `total` can be zero, handle that case before calculating the percentage.

## 4. Build an empty state

An empty state explains why there is no content and offers a useful next step:

```tsx
import { Button, Heading, Stack, Text } from "@chakra-ui/react";

function EmptyCourses({ onCreate }: { onCreate: () => void }) {
  return (
    <Stack align="center" textAlign="center" p="8" gap="3">
      <Heading size="md">No courses yet</Heading>
      <Text color="gray.600">Add a course to begin building your learning plan.</Text>
      <Button colorPalette="teal" onClick={onCreate}>Add a course</Button>
    </Stack>
  );
}
```

An empty state should not merely say “Nothing.” Describe what is empty and what action may help.

## 5. Distinguish loading from empty and error

These states mean different things:

- **Loading:** a request is in progress.
- **Empty:** loading succeeded, but there are no records.
- **Error:** the request failed or could not be completed.
- **Loaded:** content is available.

Do not display the empty state before the request finishes. Otherwise, a temporary empty array may look like a successful result with no data.

## 6. Render each state explicitly

```tsx
type CourseState =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "success"; courses: Course[] };

function CourseRegion({ state }: { state: CourseState }) {
  if (state.status === "loading") return <LoadingMessage />;
  if (state.status === "error") return <Text role="alert">{state.message}</Text>;
  if (state.courses.length === 0) return <EmptyCourses onCreate={() => {}} />;
  return <CourseGrid courses={state.courses} />;
}
```

A discriminated union makes the possible states explicit. In a real component, pass the create action down instead of using an empty function.

## 7. Prevent misleading progress

Use a progress bar only when you know the completed amount or can estimate it meaningfully. For an unknown-duration request, a spinner or indeterminate progress indicator is more honest than a made-up percentage.

For known completion, clamp a percentage to the valid range:

```ts
function getPercent(done: number, total: number) {
  if (total <= 0) return 0;
  return Math.max(0, Math.min(100, (done / total) * 100));
}
```

## 8. Common mistakes

- **Showing empty before loading finishes:** distinguish the request state.
- **Using a spinner without context:** add a concise loading message when useful.
- **Inventing a progress percentage:** use indeterminate feedback if the duration is unknown.
- **Showing only a blank page:** explain empty and failure conditions.
- **Announcing every progress tick:** keep live updates useful and not excessively frequent.
- **Leaving skeletons forever:** connect them to actual loading state.

## Exercises with answers

### Exercise 1: Choose a state

The request has not finished. Should the page show an empty state?

**Answer:** No. It should show a loading state until the request completes.

### Exercise 2: Show exact completion

A learner completed 4 out of 10 lessons. What percentage is complete?

**Answer:** `40%`, calculated as `(4 / 10) * 100`.

### Exercise 3: Unknown duration

A file upload has no reliable remaining-time estimate. Should you show `70%` just to reassure the user?

**Answer:** No. Use indeterminate progress or another honest loading indicator.

### Exercise 4: Improve an empty message

Replace “No data” with a helpful course-list message.

**Answer:** “No courses yet. Add a course to begin building your learning plan.”

### Exercise 5: Handle zero total

Why should percentage code check `total` before dividing?

**Answer:** Division by zero is invalid for the intended calculation and would produce a misleading result.

## Coding challenge: Build a course loading region

Create a region with loading, error, empty, and loaded branches. One solution pattern:

```tsx
function CourseRegion({ loading, error, courses, onCreate }: Props) {
  if (loading) return <LoadingMessage />;
  if (error) return <Text role="alert">{error}</Text>;
  if (courses.length === 0) return <EmptyCourses onCreate={onCreate} />;
  return <CourseGrid courses={courses} />;
}
```

Define `Props` with `loading: boolean`, `error: string | null`, `courses: Course[]`, and `onCreate: () => void`. Implement `CourseGrid` to map each course to a card with a stable ID key. Verify all four states by passing sample props.

## Key takeaways

- Loading, empty, error, and success are separate interface states.
- Use skeletons for known content shapes and spinners for waits.
- Use progress only when a meaningful amount is known.
- Empty states should explain the situation and offer a useful next action.
- Handle zero totals and other edge cases in calculations.
