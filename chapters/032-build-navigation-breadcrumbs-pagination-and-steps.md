# Chapter 032 - Build Navigation with Breadcrumbs, Pagination, and Steps

## What you will learn

Navigation components help people understand location, move through large result sets, or complete a multi-part task. Breadcrumbs show where a page sits in a hierarchy. Pagination divides many results into pages. Steps show progress through a sequence.

## 1. Show location with breadcrumbs

```tsx
import { Breadcrumb } from "@chakra-ui/react";

function CourseBreadcrumbs() {
  return (
    <Breadcrumb.Root>
      <Breadcrumb.List>
        <Breadcrumb.Item>
          <Breadcrumb.Link href="/">Home</Breadcrumb.Link>
        </Breadcrumb.Item>
        <Breadcrumb.Separator />
        <Breadcrumb.Item>
          <Breadcrumb.Link href="/courses">Courses</Breadcrumb.Link>
        </Breadcrumb.Item>
        <Breadcrumb.Separator />
        <Breadcrumb.Item>
          <Breadcrumb.CurrentLink>Layout basics</Breadcrumb.CurrentLink>
        </Breadcrumb.Item>
      </Breadcrumb.List>
    </Breadcrumb.Root>
  );
}
```

The previous levels are links, and the current page is not. Keep breadcrumb names short and in the same hierarchy as the site's navigation.

## 2. Paginate a large result set

Pagination is useful when many records would be slow or tiring to scan at once. Chakra UI's pagination root tracks the total item count and page size:

```tsx
import { Pagination } from "@chakra-ui/react";

function CoursePagination({ count, onPageChange }: {
  count: number;
  onPageChange: (page: number) => void;
}) {
  return (
    <Pagination.Root
      count={count}
      pageSize={10}
      defaultPage={1}
      onPageChange={(details) => onPageChange(details.page)}
    >
      <Pagination.PrevTrigger aria-label="Previous page">Previous</Pagination.PrevTrigger>
      <Pagination.Items />
      <Pagination.NextTrigger aria-label="Next page">Next</Pagination.NextTrigger>
      <Pagination.PageText />
    </Pagination.Root>
  );
}
```

Pagination by itself does not automatically fetch or slice your data. Use the current page to select the records to display or to request the corresponding page from a service.

A simple client-side slice:

```tsx
const start = (page - 1) * pageSize;
const visibleCourses = courses.slice(start, start + pageSize);
```

For 25 courses and a page size of 10, page 1 uses indexes 0 through 9, page 2 uses 10 through 19, and page 3 uses 20 through 24.

## 3. Link-based pagination

Pagination can render links if each page has a URL. Use the component's link mode and provide a page URL function when a page should be navigable and shareable. For client state without a route change, button-based pagination is a simpler fit.

## 4. Show progress through steps

A stepper shows a sequence such as account details, preferences, and review:

```tsx
import { Steps } from "@chakra-ui/react";

function SignupSteps() {
  return (
    <Steps.Root count={3} defaultStep={0} linear>
      <Steps.List>
        <Steps.Item index={0}>
          <Steps.Trigger>
            <Steps.Indicator />
            <Steps.Title>Account</Steps.Title>
            <Steps.Description>Enter your details</Steps.Description>
          </Steps.Trigger>
          <Steps.Separator />
        </Steps.Item>
        <Steps.Item index={1}>
          <Steps.Trigger>
            <Steps.Indicator />
            <Steps.Title>Preferences</Steps.Title>
            <Steps.Description>Choose a plan</Steps.Description>
          </Steps.Trigger>
          <Steps.Separator />
        </Steps.Item>
        <Steps.Item index={2}>
          <Steps.Trigger>
            <Steps.Indicator />
            <Steps.Title>Review</Steps.Title>
            <Steps.Description>Confirm details</Steps.Description>
          </Steps.Trigger>
        </Steps.Item>
      </Steps.List>
      <Steps.Content index={0}>Account form</Steps.Content>
      <Steps.Content index={1}>Preferences form</Steps.Content>
      <Steps.Content index={2}>Review your information</Steps.Content>
      <Steps.CompletedContent>All steps are complete.</Steps.CompletedContent>
      <Steps.PrevTrigger>Back</Steps.PrevTrigger>
      <Steps.NextTrigger>Continue</Steps.NextTrigger>
    </Steps.Root>
  );
}
```

The step index starts at zero in the component structure. `count` is the number of steps. `linear` requires steps to be completed in order. Use validation before moving forward when the current step has required fields.

## 5. Choose the right pattern

- Breadcrumbs answer, “Where am I in this hierarchy?”
- Pagination answers, “Which slice of this long result set am I viewing?”
- Steps answer, “Where am I in this task sequence?”

Do not use a stepper for unrelated pages or a breadcrumb for a linear form process.

## 6. Make navigation clear

Use descriptive labels such as “Previous page,” “Continue,” and “Review.” Preserve the current location or active page visually and programmatically. For long result sets, announce or display which page is shown and how many results are visible.

## 7. Common mistakes

- **Breadcrumb current page is a link to itself:** use a current-page item.
- **Page count and page size mismatch:** calculate visible records using the same page size passed to pagination.
- **Assuming pagination loads data automatically:** connect page changes to local slicing or a data request.
- **Starting a step index at one:** check whether the component API expects a zero-based index.
- **Allowing users to skip required steps:** validate before advancing in a linear workflow.
- **Using steps for navigation among unrelated content:** use links or tabs instead.

## Exercises with answers

### Exercise 1: Identify breadcrumb links

Should the current page in a breadcrumb usually be a link?

**Answer:** No. Prior locations are links; the current page is identified as the current item.

### Exercise 2: Calculate a page slice

There are 26 items, page size is 10, and the selected page is 3. How many items should appear?

**Answer:** Six items, indexes 20 through 25.

### Exercise 3: Pagination versus steps

A catalog has 100 courses. Which component divides the results into manageable groups?

**Answer:** Pagination.

### Exercise 4: Workflow progress

A user must complete three required screens in order. Which component can show that sequence?

**Answer:** Steps with a linear progression and validation.

### Exercise 5: Page index

What is the start index for page 4 with a page size of 10?

**Answer:** `(4 - 1) * 10 = 30`.

## Coding challenge: Build a paginated course list

Show 10 records per page and update the displayed list when the page changes. Core solution:

```tsx
function PaginatedCourses({ courses }: { courses: Course[] }) {
  const pageSize = 10;
  const [page, setPage] = useState(1);
  const start = (page - 1) * pageSize;
  const visible = courses.slice(start, start + pageSize);

  return (
    <Stack gap="4">
      <Text>Showing {visible.length} of {courses.length} courses</Text>
      <CourseGrid courses={visible} />
      <Pagination.Root
        count={courses.length}
        pageSize={pageSize}
        page={page}
        onPageChange={(details) => setPage(details.page)}
      >
        <Pagination.PrevTrigger>Previous</Pagination.PrevTrigger>
        <Pagination.Items />
        <Pagination.NextTrigger>Next</Pagination.NextTrigger>
        <Pagination.PageText />
      </Pagination.Root>
    </Stack>
  );
}
```

Define a `CourseGrid` that maps stable course IDs to cards. Test fewer than 10 items, exactly 10, and more than 10 so you confirm the final page is correct.

## Key takeaways

- Breadcrumbs show hierarchy, pagination divides results, and steps show process progress.
- Connect pagination state to the data being rendered.
- Use meaningful labels and identify the current location or step.
- Validate required steps before allowing a user to continue.
- Check page-size boundaries and final-page behavior.
