# Chapter 040 - Improve Rendering and Interface Performance

## What you will learn

A responsive interface should remain smooth as data and interactions grow. Performance work starts by measuring a real problem, then choosing a targeted fix. This chapter covers list rendering, derived values, memoization, image sizing, and avoiding unnecessary work.

## 1. Start with the biggest user-visible problem

Before optimizing, ask:

- Is the page slow to open?
- Does typing lag in a search field?
- Does scrolling a long list stutter?
- Does a component rerender much more often than expected?

Use browser performance tools and React profiling tools to find the slow portion. Avoid adding memoization everywhere without evidence. Extra complexity can make code harder to change without improving the experience.

## 2. Keep list keys stable

```tsx
{courses.map((course) => (
  <CourseCard key={course.id} course={course} />
))}
```

Stable IDs let React match records when the list changes. Avoid array indexes when items may be inserted, removed, or reordered.

## 3. Derive data efficiently

A small filtering operation can be calculated during render:

```tsx
const visibleCourses = courses.filter((course) =>
  course.title.toLowerCase().includes(query.toLowerCase()),
);
```

If profiling shows the computation is expensive and the input dependencies change less often, memoize the result:

```tsx
const visibleCourses = useMemo(
  () => courses.filter((course) => course.title.toLowerCase().includes(query.toLowerCase())),
  [courses, query],
);
```

`useMemo` is a performance hint, not a correctness requirement. The calculation should produce the same result without it.

## 4. Avoid unnecessary child renders carefully

`React.memo` can skip rendering a component when its props have not changed:

```tsx
const CourseRow = memo(function CourseRow({ course }: { course: Course }) {
  return <Text>{course.title}</Text>;
});
```

This helps only when rerendering is measurably costly and props remain referentially stable. If a new object or callback is created for every render, memoization may not skip work. Measure before adding it.

## 5. Avoid recreating expensive objects in loops

```tsx
const cardData = courses.map((course) => ({
  id: course.id,
  label: `${course.title} - ${course.completedLessons} lessons`,
}));
```

Do not build the same derived object repeatedly inside deeply nested rendering if it is expensive. Keep data transformations clear and move costly work into a memoized calculation when profiling supports it.

## 6. Render large lists wisely

Thousands of DOM nodes can slow rendering and scrolling. Consider:

- pagination for long result sets
- virtualization to render only visible rows
- server-side filtering and paging
- a smaller initial result set with a search or filter

Do not virtualize a short list just because a library is available. Virtualization can affect keyboard navigation and screen-reader context, so test it carefully.

## 7. Size images and prevent layout shift

Provide image dimensions or an aspect ratio so the browser can reserve space before an image loads:

```tsx
<Image
  src="/images/course-cover.jpg"
  alt="A learner arranging interface cards on a screen"
  aspectRatio="16 / 9"
  objectFit="cover"
/>
```

Use appropriately sized image files. A huge image displayed as a small thumbnail still costs download and decode time.

## 8. Keep interactions responsive

If filtering a very large dataset on each keystroke feels slow, consider debouncing the query, moving search to the server, or narrowing the dataset. Keep input feedback immediate when possible and communicate when a request is pending.

Do not place state so high in the tree that every keystroke rerenders unrelated sections. Keep state near the parts that need it, or split the component where profiling shows a useful boundary.

## 9. Common mistakes

- **Memoizing every component:** measure first.
- **Using unstable keys:** use stable record IDs.
- **Ignoring very large DOM lists:** paginate or virtualize if actual performance requires it.
- **Downloading oversized images:** provide suitable files and dimensions.
- **Optimizing a guess:** profile a real slowdown.
- **Breaking accessibility with virtualization:** preserve keyboard and assistive-technology usability.
- **Using stale dependency lists in hooks:** include all values used by a memoized calculation or callback.

## Exercises with answers

### Exercise 1: First performance step

Should you add `memo` before identifying the slow interaction?

**Answer:** No. Measure or profile the real problem first.

### Exercise 2: List key

Which is a better key for changing data, stable `course.id` or the array index?

**Answer:** Stable `course.id`.

### Exercise 3: Use memoization

When is `useMemo` most helpful?

**Answer:** When a measured expensive calculation can be reused while its dependencies remain the same.

### Exercise 4: Many records

Name two approaches for a list with thousands of items.

**Answer:** Pagination and virtualization are two options. Server-side filtering can also reduce the result set.

### Exercise 5: Image layout shift

How can reserving an image's aspect ratio help?

**Answer:** It reserves space before the image loads, reducing unexpected layout movement.

## Coding challenge: Optimize a measured course filter

Start with a list and search query, then memoize the filter result only if profiling shows it is expensive:

```tsx
function CourseSearch({ courses }: { courses: Course[] }) {
  const [query, setQuery] = useState("");
  const visible = useMemo(() => {
    const normalized = query.trim().toLowerCase();
    return courses.filter((course) => course.title.toLowerCase().includes(normalized));
  }, [courses, query]);

  return (
    <Stack gap="4">
      <Field.Root>
        <Field.Label>Search courses</Field.Label>
        <Input value={query} onChange={(event) => setQuery(event.target.value)} />
      </Field.Root>
      <CourseGrid courses={visible} />
    </Stack>
  );
}
```

Compare behavior before and after on a realistic dataset. Confirm that the dependency list includes every value used by the calculation and that the results remain correct.

## Key takeaways

- Measure performance before optimizing.
- Use stable keys and sensible data boundaries.
- Memoize expensive work only when it improves measured behavior.
- Use paging or virtualization for genuinely large collections.
- Optimize images and prevent layout shift while preserving accessibility.
