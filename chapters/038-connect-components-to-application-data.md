# Chapter 038 - Connect Components to Application Data

## What you will learn

A user interface usually displays data from an application, service, or local store. This chapter explains how to separate data from presentation, represent loading and error states, pass data into Chakra components, and submit changes without making components depend on a specific server implementation.

## 1. Separate data and display

A course record can be represented as a typed object:

```ts
type Course = {
  id: string;
  title: string;
  summary: string;
  completedLessons: number;
  totalLessons: number;
};
```

A card can focus on presenting one course:

```tsx
function CourseCard({ course }: { course: Course }) {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Heading size="md">{course.title}</Heading>
      <Text mt="2">{course.summary}</Text>
      <Text mt="3">{course.completedLessons} of {course.totalLessons} lessons</Text>
    </Box>
  );
}
```

The data source can change without redesigning the card. This separation also makes the display component easy to test with sample objects.

## 2. Represent the request state

A request has several possible outcomes. A discriminated union makes them explicit:

```ts
type CoursesState =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "success"; courses: Course[] };
```

This prevents a blank screen from being the only signal. Render each state deliberately:

```tsx
function CourseContent({ state }: { state: CoursesState }) {
  if (state.status === "loading") return <LoadingMessage />;
  if (state.status === "error") return <Alert.Root status="error"><Alert.Indicator /><Alert.Content><Alert.Title>Courses could not load</Alert.Title><Alert.Description>{state.message}</Alert.Description></Alert.Content></Alert.Root>;
  if (state.courses.length === 0) return <EmptyCourses onCreate={() => {}} />;
  return <SimpleGrid columns={{ base: 1, md: 2 }} gap="4">{state.courses.map((course) => <CourseCard key={course.id} course={course} />)}</SimpleGrid>;
}
```

In a complete app, pass the real creation callback instead of a placeholder.

## 3. Load data with an effect

For a small learning example, a React effect can start a fetch after the component mounts. Abort the request if the component unmounts before the response arrives:

```tsx
function CoursesPage() {
  const [state, setState] = useState<CoursesState>({ status: "loading" });

  useEffect(() => {
    const controller = new AbortController();

    async function loadCourses() {
      try {
        const response = await fetch("/api/courses", { signal: controller.signal });
        if (!response.ok) throw new Error("The course request failed.");
        const courses = (await response.json()) as Course[];
        setState({ status: "success", courses });
      } catch (error) {
        if (controller.signal.aborted) return;
        setState({
          status: "error",
          message: error instanceof Error ? error.message : "An unexpected error occurred.",
        });
      }
    }

    loadCourses();
    return () => controller.abort();
  }, []);

  return <CourseContent state={state} />;
}
```

The URL is an example endpoint that must exist in your application. `response.ok` checks for an HTTP success status. JSON parsing can fail, and real apps should validate the received shape rather than assuming the remote value matches a TypeScript type. A type assertion does not validate data at runtime.

For larger applications, a data-fetching library or framework loader can manage caching, retries, deduplication, and server rendering. Keep the UI's loading, error, and success states even when another tool manages the request.

## 4. Keep data validation explicit

TypeScript types disappear at runtime. Check untrusted values before using them. A simple guard might confirm the fields you display:

```ts
function isCourse(value: unknown): value is Course {
  if (!value || typeof value !== "object") return false;
  const item = value as Record<string, unknown>;
  return typeof item.id === "string"
    && typeof item.title === "string"
    && typeof item.summary === "string"
    && typeof item.completedLessons === "number"
    && typeof item.totalLessons === "number";
}
```

A production application may use a schema validation package. Regardless of method, validate external data at the boundary before passing it deep into components.

## 5. Submit changes and show feedback

```tsx
async function saveCourse(course: Course) {
  setSaving(true);
  setError(null);

  try {
    const response = await fetch(`/api/courses/${course.id}`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(course),
    });
    if (!response.ok) throw new Error("The course could not be saved.");
    toaster.create({ title: "Course saved", type: "success" });
  } catch (error) {
    setError(error instanceof Error ? error.message : "Try again later.");
  } finally {
    setSaving(false);
  }
}
```

Disable duplicate submission while saving. Keep entered values after failure, show an actionable error, and only show success after the request succeeds.

## 6. Pass callbacks down

A presentational card can receive an `onOpen` callback rather than knowing how routing works:

```tsx
function CourseCard({ course, onOpen }: {
  course: Course;
  onOpen: (id: string) => void;
}) {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Heading size="md">{course.title}</Heading>
      <Button mt="4" onClick={() => onOpen(course.id)}>Open course</Button>
    </Box>
  );
}
```

The page can connect the callback to a router, while the card remains reusable.

## 7. Common mistakes

- **Rendering an empty list while the request is pending:** track loading explicitly.
- **Assuming a type assertion checks server data:** validate runtime values.
- **Ignoring non-success response statuses:** check `response.ok`.
- **Showing success before persistence:** wait for a successful response.
- **Not aborting stale requests:** use request cancellation where appropriate.
- **Putting fetching logic in every card:** load data at a suitable owner and pass records down.
- **Losing form values on failure:** preserve user work so it can be retried.

## Exercises with answers

### Exercise 1: Name request states

Name three common request outcomes that the UI should distinguish.

**Answer:** Loading, error, and success. Success may contain records or an empty list.

### Exercise 2: Runtime data

Does `await response.json() as Course[]` validate the server data?

**Answer:** No. The assertion only tells TypeScript what the developer expects. Add a runtime schema or guard.

### Exercise 3: Check response status

What property helps determine whether a fetch response is an HTTP success?

**Answer:** `response.ok`.

### Exercise 4: Loading state

When should the interface display an empty-state message?

**Answer:** After the request succeeds and the returned collection is empty.

### Exercise 5: Component responsibility

Should a reusable course card contain a hard-coded API request to load its own course?

**Answer:** Usually no. A page or data layer should load records and pass course data into the card.

## Coding challenge: Build a data-driven course panel

Define a typed course record, render loading/error/empty/list branches, and include an `onOpen` callback. The key solution pattern:

```tsx
function CoursePanel({ state, onOpen }: {
  state: CoursesState;
  onOpen: (id: string) => void;
}) {
  if (state.status === "loading") return <LoadingMessage />;
  if (state.status === "error") return <Text role="alert">{state.message}</Text>;
  if (state.courses.length === 0) return <Text>No courses yet. Create one to get started.</Text>;

  return (
    <SimpleGrid columns={{ base: 1, md: 2 }} gap="4">
      {state.courses.map((course) => (
        <CourseCard key={course.id} course={course} onOpen={onOpen} />
      ))}
    </SimpleGrid>
  );
}
```

Add a sample loading state, a sample error state, an empty success state, and a success state with two courses. Confirm each branch gives the user a clear next step.

## Key takeaways

- Keep data model, fetching, and display responsibilities understandable.
- Represent loading, error, empty, and populated states explicitly.
- Validate untrusted response data at runtime.
- Connect actions to real requests and report their outcome honestly.
- Pass data and callbacks into reusable components.
