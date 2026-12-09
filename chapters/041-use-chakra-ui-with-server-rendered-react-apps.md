# Chapter 041 - Use Chakra UI with Server-Rendered React Apps

## What you will learn

Server rendering can send HTML before the browser runs the full application, which can improve initial display and support search indexing. Frameworks with React Server Components also separate server-only work from interactive client components. This chapter explains where Chakra UI components fit, how to place providers, and how to avoid common hydration problems.

## 1. Server rendering and hydration

In server rendering, a server prepares HTML for the first page view. The browser then loads JavaScript and connects interactive behavior to that HTML. This connection is called hydration.

A hydration mismatch happens when the server HTML and the first client render do not match. For example, the server might render a light-mode icon while the client immediately renders a dark-mode icon. Keep the initial output deterministic or delay client-only values until the browser can resolve them.

## 2. Chakra components and client boundaries

Many Chakra components can appear in server-rendered pages. Components that use React state, browser APIs, or interactive hooks need client behavior. In a framework that supports React Server Components, use a client boundary for hooks, event handlers, or APIs that must run in the browser.

```tsx
"use client";

import { Button, useDisclosure } from "@chakra-ui/react";

export function ClientAction() {
  const disclosure = useDisclosure();
  return <Button onClick={disclosure.onToggle}>Toggle details</Button>;
}
```

The directive belongs at the top of the client component file. Keep the client boundary as small as the interaction allows. A server component can load data and pass serializable values to a client component.

## 3. Put the provider at the application boundary

A provider should wrap the part of the app that uses Chakra UI context. In frameworks with server/client component boundaries, the provider is commonly a client component imported by the root layout:

```tsx
"use client";

import { ChakraProvider, defaultSystem } from "@chakra-ui/react";
import type { PropsWithChildren } from "react";

export function AppProvider({ children }: PropsWithChildren) {
  return <ChakraProvider value={defaultSystem}>{children}</ChakraProvider>;
}
```

Use the app's custom system instead of `defaultSystem` when the project defines one. Follow the framework's rendering and style-cache setup for the installed Chakra version. Do not move framework-specific cache configuration blindly between frameworks.

## 4. Keep server work on the server

A server component can load information and render Chakra layout components:

```tsx
import { Heading, Stack, Text } from "@chakra-ui/react";

export default async function CoursePage() {
  const course = await loadCourse();

  return (
    <Stack as="main" maxW="3xl" mx="auto" p="8" gap="4">
      <Heading>{course.title}</Heading>
      <Text>{course.summary}</Text>
    </Stack>
  );
}
```

The `loadCourse` function represents framework-specific server data access. Do not send secrets or server-only modules into client components. Pass only the data needed by the interactive UI.

## 5. Handle theme-dependent UI

Color mode may be determined from browser storage or system preferences, which the server cannot always know. Theme-aware CSS tokens can render both modes without changing the component's text structure. For a label or icon that depends on the current mode, render a stable placeholder until the client has mounted or use the framework's color-mode utilities.

```tsx
function ThemeToggleArea() {
  return (
    <ClientOnly fallback={<Skeleton boxSize="10" />}>
      <ColorModeButton />
    </ClientOnly>
  );
}
```

`ClientOnly` represents the client-only wrapper from the project setup. Use the actual exported wrapper in your app. Do not rely on browser-only state during the server render.

## 6. Avoid common hydration causes

- Reading `window`, `document`, or `localStorage` during server rendering.
- Rendering the current time or random value independently on server and client.
- Displaying a mode-dependent icon before the client knows the saved preference.
- Rendering different text based on browser width on the server and during initial hydration.
- Using provider configurations that differ between server and client.

Prefer CSS responsive props for layout because CSS can adapt after render without changing the initial element tree.

## 7. Use hooks and event handlers in client components

```tsx
"use client";

import { useState } from "react";
import { Button, Text } from "@chakra-ui/react";

export function ExpandableSummary({ summary }: { summary: string }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <Button onClick={() => setOpen((value) => !value)}>
        {open ? "Hide summary" : "Show summary"}
      </Button>
      {open && <Text>{summary}</Text>}
    </section>
  );
}
```

The server can provide the `summary` string. The client component owns the interactive open state.

## 8. Common mistakes

- **Adding a client directive to every file:** keep client boundaries where interaction or browser APIs require them.
- **Using browser APIs in a server component:** move that logic to a client component or server-safe abstraction.
- **Hydration mismatch from theme or randomness:** make initial output stable or defer browser-only display.
- **Provider missing around rendered components:** wrap the intended application tree.
- **Passing non-serializable values across a server/client boundary:** pass plain data and define callbacks inside the client boundary.
- **Sending server secrets to the browser:** keep credentials and server-only modules on the server.

## Exercises with answers

### Exercise 1: Define hydration

What happens during hydration?

**Answer:** The browser connects client-side React behavior to the HTML prepared by the server.

### Exercise 2: Choose a client boundary

A component uses `useState` and an `onClick` handler. Where should it run?

**Answer:** Inside a client component boundary in a framework that uses React Server Components.

### Exercise 3: Browser width

Should a server component read `window.innerWidth` to choose a grid column count?

**Answer:** No. Use responsive CSS styles so layout adapts in the browser without changing the initial server output.

### Exercise 4: Theme icon mismatch

Why may a dark-mode icon cause hydration mismatch?

**Answer:** The server may not know the user's saved or system theme, so its initial icon can differ from the client's first output.

### Exercise 5: Protect credentials

Should an API secret be passed as a prop to a client component?

**Answer:** No. Keep secrets on the server and pass only data the browser needs.

## Coding challenge: Split a course page by responsibility

Create a server-rendered page that loads course data and a small client component that toggles extra details. The client component is shown in Section 7. The server page should pass only serializable course fields such as `title`, `summary`, and `details`. Verify that the initial HTML has a stable title and summary, then test the button interaction after hydration.

## Key takeaways

- Server rendering produces initial HTML; hydration attaches browser behavior.
- Keep hooks and browser interactions in client components when required by the framework.
- Put providers at the right application boundary and use the same system consistently.
- Use responsive CSS and stable initial output to avoid hydration mismatch.
- Keep secrets and server-only logic on the server.
