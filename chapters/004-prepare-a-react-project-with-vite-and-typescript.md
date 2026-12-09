# Chapter 004 - Prepare a React Project with Vite and TypeScript

## What you will learn

Before adding Chakra UI, set up a React project that can display a page and check your code for common mistakes. This chapter introduces the project files, explains how to start and build an app, and shows how JavaScript projects differ from TypeScript projects. The examples assume a recent Node.js installation and use Vite as the development server and build tool.

## 1. What a project setup does

A React project needs more than a component. It also needs a browser entry point, a way to transform JSX, a development server, and packages. A build tool coordinates those pieces.

- **Node.js** runs development tools and package scripts on your computer.
- **npm** installs packages and runs scripts.
- **Vite** starts a fast local development server and produces a production build.
- **React** builds the component tree and updates the page.
- **TypeScript** adds static type checking to JavaScript code.

A project created with a starter template commonly contains:

```text
my-ui-project/
├── index.html
├── package.json
├── src/
│   ├── App.tsx
│   └── main.tsx
├── tsconfig.json
└── vite.config.ts
```

Names can vary between templates. The important idea is that `index.html` provides the page shell, `main.tsx` starts the React app, and `App.tsx` contains the main interface.

## 2. Create and run a Vite project

Check that Node.js and npm are installed:

```bash
node --version
npm --version
```

If each command prints a version, your terminal can find the tools. Create a React and TypeScript project with Vite:

```bash
npm create vite@latest my-ui-project -- --template react-ts
cd my-ui-project
npm install
npm run dev
```

The terminal prints a local address for the development server. Open that address in your browser. Keep the terminal running while you work. Stop the server with `Ctrl+C`.

For a JavaScript-only starter, choose the `react` template instead of `react-ts`. TypeScript examples in this course use `.tsx` files. JavaScript JSX files commonly use `.jsx`.

## 3. Read `package.json`

`package.json` describes the project, its dependencies, and the commands it can run.

```json
{
  "name": "my-ui-project",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "...",
    "react-dom": "..."
  },
  "devDependencies": {
    "typescript": "...",
    "vite": "..."
  }
}
```

Exact version numbers depend on when the project is created. Do not copy the dots as version numbers. `npm install` reads the actual dependency configuration and records installed package versions.

Scripts give short names to commands:

- `npm run dev` starts the development server.
- `npm run build` checks and prepares production files.
- `npm run preview` serves the production build locally for a quick check.

A dependency is a package the application uses. A development dependency is commonly a tool used to build, test, or check the app.

## 4. Find the React entry point

A typical Vite entry file finds a root element in the HTML page and asks React to render the application there:

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

const rootElement = document.getElementById("root");

if (!rootElement) {
  throw new Error("The root element was not found.");
}

createRoot(rootElement).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

The HTML file has a matching element and module script:

```html
<div id="root"></div>
<script type="module" src="/src/main.tsx"></script>
```

The ID must match. If the HTML element is named `app-root` while the code searches for `root`, the app cannot mount.

`StrictMode` helps expose some development-time problems. It does not add a visible wrapper to the page. Development checks may call certain logic more than once, so avoid putting one-time external actions directly in render logic.

## 5. Build your first app component

Replace the starter component with a small interface:

```tsx
// src/App.tsx
function App() {
  return (
    <main>
      <h1>My learning dashboard</h1>
      <p>Today I will practice React components.</p>
      <button type="button">Start lesson</button>
    </main>
  );
}

export default App;
```

A function component returns JSX. `export default App` makes it available to `main.tsx`. The button's `type="button"` prevents accidental form submission if it is later placed inside a form.

Save the file while `npm run dev` is running. Vite updates the browser when source files change. This is called hot module replacement. It shortens the edit, save, and inspect cycle.

## 6. Add a simple reusable component

Create `src/components/LearningCard.tsx`:

```tsx
// src/components/LearningCard.tsx
export type LearningCardProps = {
  title: string;
  description: string;
  lessonNumber: number;
};

export function LearningCard({
  title,
  description,
  lessonNumber,
}: LearningCardProps) {
  return (
    <article>
      <p>Lesson {lessonNumber}</p>
      <h2>{title}</h2>
      <p>{description}</p>
    </article>
  );
}
```

Use it in `App.tsx`:

```tsx
import { LearningCard } from "./components/LearningCard";

function App() {
  return (
    <main>
      <h1>My learning dashboard</h1>
      <LearningCard
        lessonNumber={1}
        title="JSX foundations"
        description="Describe an interface with React elements."
      />
      <LearningCard
        lessonNumber={2}
        title="Reusable components"
        description="Pass data to a component with props."
      />
    </main>
  );
}

export default App;
```

The type says which props a card expects. TypeScript can report that `title` is missing, that `lessonNumber` is text instead of a number, or that an unrecognized property was supplied.

## 7. TypeScript essentials for UI work

TypeScript lets you describe the shape of values. It checks many mistakes while you write code, before the app runs.

```ts
type Learner = {
  name: string;
  completedLessons: number;
  active: boolean;
};

const learner: Learner = {
  name: "Asha",
  completedLessons: 2,
  active: true,
};
```

Common basic types include `string`, `number`, and `boolean`. Use an array type when a value contains multiple items:

```ts
const lessonTitles: string[] = ["JSX", "Props", "State"];
```

A union type lists accepted alternatives:

```ts
type LessonStatus = "planned" | "in-progress" | "complete";

function StatusLabel({ status }: { status: LessonStatus }) {
  return <p>Status: {status}</p>;
}
```

`<StatusLabel status="complete" />` is valid, while `status="finished"` is rejected until `finished` is added to the union.

For optional props, add a question mark:

```tsx
type GreetingProps = {
  name?: string;
};

function Greeting({ name = "learner" }: GreetingProps) {
  return <p>Hello, {name}!</p>;
}
```

The `name` prop may be absent. The default gives the component a useful value in that case.

## 8. Use state with a type-aware component

TypeScript can infer many state types from the initial value:

```tsx
import { useState } from "react";

function LessonCounter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((current) => current + 1)}>
      Completed lessons: {count}
    </button>
  );
}
```

Because the initial value is a number, TypeScript treats `count` as a number. For a value with several possible strings, provide a union explicitly:

```tsx
import { useState } from "react";

type Panel = "overview" | "lessons";

function CourseTabs() {
  const [panel, setPanel] = useState<Panel>("overview");

  return (
    <section>
      <button onClick={() => setPanel("overview")}>Overview</button>
      <button onClick={() => setPanel("lessons")}>Lessons</button>
      <p>Showing: {panel}</p>
    </section>
  );
}
```

The type parameter `<Panel>` prevents an accidental state update such as `setPanel("settings")` unless that value is part of the type.

## 9. Add Chakra UI later in the setup

This course introduces Chakra UI after the project structure is clear. A current Chakra UI React setup typically installs the UI package and its styling dependency, then wraps the app with a provider at the root. A generated provider module may compose the styling provider and color-mode support. The exact package and provider setup belongs in Chapter 005, so avoid mixing starter-template troubleshooting with UI-component styling yet.

For now, make sure your React app runs before adding another dependency. This makes it easier to identify which change caused a problem.

## 10. Build and preview the project

Run the production build:

```bash
npm run build
```

A successful build completes without type errors and creates output files, commonly in `dist/`. Preview the built result:

```bash
npm run preview
```

The development server and production build serve different purposes. The development server helps you iterate. The production build checks that files can be prepared for deployment.

Do not manually edit generated `dist/` files. They are produced from your source files and can be recreated by running the build again.

## 11. Common setup problems

- **`npm` is not recognized:** install Node.js, reopen the terminal, then check `node --version` and `npm --version` again.
- **The browser cannot connect:** confirm `npm run dev` is still running and use the exact local address printed in the terminal.
- **The page is blank:** inspect the browser console and terminal. Check that the HTML root ID matches the ID queried in `main.tsx`.
- **A module cannot be found:** verify the file name, folder, import path, and capitalization. Some systems treat capitalization strictly.
- **A dependency import fails:** run `npm install`, confirm the package is listed in the project configuration, and restart the server if needed.
- **TypeScript rejects a prop:** compare the component's prop type with the value being passed. Do not silence the error until you understand it.
- **A build succeeds but an old page appears:** check that you are viewing the current local server and not an older preview tab.

## Exercises with answers

### Exercise 1: Match the project files

Which file usually contains the main React component, and which file starts rendering the React tree?

**Answer:** `App.tsx` usually contains the main app component. `main.tsx` locates the HTML root and starts React rendering.

### Exercise 2: Find the type error

Why is this value invalid for the declared type?

```ts
type Course = { title: string; lessons: number };
const course: Course = { title: "UI Basics", lessons: "five" };
```

**Answer:** `lessons` must be a number, but `"five"` is a string. One valid correction is `lessons: 5`.

### Exercise 3: Make the prop optional

Change the type so `nickname` can be omitted and use `"Guest"` when it is missing.

```tsx
type UserProps = { nickname: string };
```

**Answer:**

```tsx
type UserProps = { nickname?: string };

function User({ nickname = "Guest" }: UserProps) {
  return <p>Hello, {nickname}</p>;
}
```

### Exercise 4: Spot the root mismatch

The HTML contains `<div id="app"></div>`, but `main.tsx` calls `document.getElementById("root")`. Why does rendering fail?

**Answer:** The requested element does not exist because the IDs differ. Change one side so both use `app` or both use `root`.

### Exercise 5: Pick the command

Which command starts the development server, and which prepares production output?

**Answer:** `npm run dev` starts the development server. `npm run build` prepares production output and runs the configured checks.

### Exercise 6: Fix the component use

The card expects a numeric `lessonNumber`, but the component is used like this. Fix it.

```tsx
<LearningCard lessonNumber="3" title="Layout" description="Arrange content." />
```

**Answer:** Pass a number with braces:

```tsx
<LearningCard lessonNumber={3} title="Layout" description="Arrange content." />
```

## Coding challenge: Build a typed lesson list

Create a `Lesson` type, define three lesson objects, and render each as an article with a title, minute count, and status. The following is a complete solution:

```tsx
type LessonStatus = "not-started" | "in-progress" | "complete";

type Lesson = {
  id: string;
  title: string;
  minutes: number;
  status: LessonStatus;
};

const lessons: Lesson[] = [
  { id: "jsx", title: "JSX foundations", minutes: 15, status: "complete" },
  { id: "props", title: "Props in practice", minutes: 20, status: "in-progress" },
  { id: "state", title: "First state value", minutes: 25, status: "not-started" },
];

function LessonList() {
  return (
    <main>
      <h1>Learning plan</h1>
      {lessons.map((lesson) => (
        <article key={lesson.id}>
          <h2>{lesson.title}</h2>
          <p>{lesson.minutes} minutes</p>
          <p>Status: {lesson.status}</p>
        </article>
      ))}
    </main>
  );
}

export default LessonList;
```

The `Lesson` type keeps every item consistent. The union limits status values to three choices. The stable `id` is used for the list key.

## Key takeaways

- A project toolchain starts, checks, and builds your React app.
- `main.tsx` connects the HTML root to the React component tree.
- `package.json` records scripts and packages.
- TypeScript describes values and component props so mistakes can be found early.
- Run the starter app before installing additional libraries, then add and verify one layer at a time.
