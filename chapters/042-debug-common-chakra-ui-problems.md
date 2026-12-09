# Chapter 042 - Debug Common Chakra UI Problems

## What you will learn

Debugging means finding the cause of an unexpected result and fixing it with evidence. This chapter gives a repeatable process for common Chakra UI issues involving installation, providers, styles, props, responsive layouts, overlays, and TypeScript.

## 1. Reproduce the issue clearly

Before changing code, record:

- what you expected
- what actually happened
- which page and control are involved
- steps to reproduce the problem
- the first relevant error from the terminal or browser console

A small reproducible example is easier to debug than a whole application with many unrelated changes.

## 2. Check the installed version

Chakra UI changed component APIs across major versions. Confirm the version in the package manager's dependency tree and compare the code style consistently. This course uses the current version 3 patterns, such as `colorPalette`, compound components, and a system passed through the provider's `value` prop.

Do not mix older and newer APIs in one component. If upgrading, follow the migration plan in Chapter 043.

## 3. Diagnose a missing style or component import

Check these in order:

1. Is the package installed in the project that runs the app?
2. Does the import path match the package export?
3. Is the component wrapped in the provider?
4. Is a custom system configured and passed to the provider?
5. Did the dev server restart after dependency or theme changes?
6. Does the browser console show a style or hydration error?

A minimal component can narrow the issue:

```tsx
function Probe() {
  return <Button colorPalette="teal">Style check</Button>;
}
```

If the button works in isolation but not in the page, investigate parent styles, props, and CSS cascade.

## 4. Inspect layout and responsive values

When an element is misplaced or clipped:

- inspect its parent display, width, padding, and overflow
- check whether a fixed width exceeds the viewport
- confirm the responsive object uses supported breakpoint names
- inspect stacking contexts and portal behavior for overlays
- temporarily add a border or background to see the element's bounds

A temporary outline can reveal whether the issue is the component's own size or the container around it.

## 5. Fix provider and context errors

If a hook or component reports that context is missing, confirm it is rendered below the required provider. Check that the provider and component use the same React root and package installation. Multiple incompatible package copies can also cause context to appear disconnected.

## 6. Read TypeScript errors from the first line

TypeScript often reports follow-up errors after the first mismatch. Start with the earliest relevant error. Check:

- misspelled prop names
- union values outside the allowed set
- missing required props
- stale generated theme types
- incorrect event detail types
- import names from another component version

Do not silence an error with `any` before understanding the mismatch.

## 7. Debug a list rendering issue

If the wrong card appears updated after reordering, inspect React keys. Use a stable record ID:

```tsx
{courses.map((course) => <CourseCard key={course.id} course={course} />)}
```

Avoid array indexes for lists whose order or membership can change.

## 8. Debug overlays

For a menu or dialog that appears behind content or gets clipped:

- inspect the component's portal setup
- inspect ancestors for `overflow: hidden`
- identify stacking contexts rather than assigning a huge z-index blindly
- test it inside the actual scroll container and dialog context
- verify it still closes and restores focus

## 9. Common debugging mistakes

- **Changing several variables at once:** make one small change and retest.
- **Ignoring the terminal:** build errors often explain a blank page.
- **Copying a different major-version example:** verify version before changing component API.
- **Changing generated CSS directly:** fix the source component or theme.
- **Adding broad `!important` rules:** locate the cascade conflict first.
- **Hiding console errors:** resolve the underlying issue.

## Exercises with answers

### Exercise 1: Missing component context

A Chakra hook reports missing context. What should you inspect first?

**Answer:** Confirm the component is rendered below the correct provider in the same application tree.

### Exercise 2: Style works in one page only

Name two things to inspect when a button style differs in one page.

**Answer:** Inspect inherited or parent CSS and the props passed in that page. Also check provider and theme consistency.

### Exercise 3: Fix reordered list behavior

Which key is safer for a list whose items can move?

**Answer:** A stable data ID rather than the array index.

### Exercise 4: Diagnose an overlay behind content

Should you immediately set an enormous z-index?

**Answer:** No. Inspect portals, overflow clipping, and stacking contexts first.

### Exercise 5: Multiple TypeScript errors

Where should you begin when many errors appear after a theme edit?

**Answer:** Begin with the first relevant error and verify the token definition and generated theme types.

## Coding challenge: Create a debugging checklist for a broken responsive card

A card overflows on a phone but looks fine on desktop. Follow this sequence and record the result:

1. Inspect the card and parent widths.
2. Replace fixed widths with `w="full"` and an appropriate `maxW` if needed.
3. Check grid columns at the narrow breakpoint.
4. Inspect long unbroken text and images.
5. Check horizontal padding and child `minW` values.
6. Test widths immediately before and after breakpoints.

One likely fix for a card inside a grid is `minW="0"`, flexible width, and a single-column base grid. Verify that the fix removes page-level horizontal scrolling without hiding content.

## Key takeaways

- Reproduce the issue and inspect the first useful error.
- Verify package version and provider context.
- Debug one variable at a time using small examples.
- Inspect actual layout constraints, breakpoints, and stacking contexts.
- Fix source configuration instead of hiding symptoms with broad overrides.
