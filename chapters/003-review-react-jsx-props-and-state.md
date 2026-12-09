# Chapter 003 - Read React JSX, Props, and State

## What you will learn

Chakra UI is used inside React components, so understanding a few React ideas makes every later example easier to read. In this chapter you will learn how JSX describes a screen, how props pass information into a component, how state remembers changing information, and how an event handler updates that state.

Examples use JavaScript and React. They focus on the parts you need before styling a component. You do not need to memorize every syntax detail today. Read each example, predict what it will display, and then compare your prediction with the explanation.

## 1. A user interface is a tree of components

A page is usually made from smaller pieces. For example, a dashboard can contain a header, a welcome message, and a course list. Each piece can be a React component.

```jsx
function WelcomeMessage() {
  return <h1>Welcome back!</h1>;
}

function Dashboard() {
  return (
    <main>
      <WelcomeMessage />
      <p>Choose a lesson to continue.</p>
    </main>
  );
}
```

`WelcomeMessage` and `Dashboard` are components. A component name begins with a capital letter. `<WelcomeMessage />` asks React to render that component in the page.

A component can contain other components. This creates a tree:

```text
Dashboard
├── WelcomeMessage
└── LessonList
    ├── LessonCard
    └── LessonCard
```

Breaking a page into small components helps you reuse parts and understand where a change belongs.

## 2. JSX describes what should appear

JSX looks like HTML inside JavaScript, but it follows JavaScript and React rules. A component returns JSX to describe its screen.

```jsx
function Tip() {
  return <p>Save your work often.</p>;
}
```

If the returned interface needs more than one sibling element, wrap them in one parent element or a fragment:

```jsx
function Tip() {
  return (
    <>
      <h2>Small habit</h2>
      <p>Save your work often.</p>
    </>
  );
}
```

A fragment groups elements without adding an extra HTML element to the page.

JSX uses `className` for a CSS class and camelCase for many attributes:

```jsx
function Profile() {
  return (
    <section className="profile">
      <label htmlFor="nickname">Nickname</label>
      <input id="nickname" />
    </section>
  );
}
```

In ordinary HTML, these attributes are commonly written as `class` and `for`. In JSX, use `className` and `htmlFor`.

## 3. Put JavaScript values into JSX

Use curly braces to place a JavaScript expression inside JSX. An expression is a value-producing piece of JavaScript, such as a variable, calculation, or function call.

```jsx
function CourseTitle() {
  const course = "React Basics";
  const lessonCount = 8;

  return (
    <p>
      {course} has {lessonCount} lessons.
    </p>
  );
}
```

The rendered text is `React Basics has 8 lessons.` Curly braces do not accept a statement such as a whole `if` block. Use an expression such as a conditional expression instead:

```jsx
function ProgressMessage() {
  const completed = 3;
  const total = 8;

  return <p>{completed === total ? "Course complete" : "Keep learning"}</p>;
}
```

You can calculate a display value before returning JSX too. That is often easier for a beginner to read:

```jsx
function Greeting() {
  const hour = 10;
  let message = "Good evening";

  if (hour < 12) {
    message = "Good morning";
  }

  return <h1>{message}</h1>;
}
```

## 4. Props pass information to a component

Props are inputs to a component. They let one component display different data while reusing the same structure.

```jsx
function LessonCard(props) {
  return (
    <article>
      <h2>{props.title}</h2>
      <p>{props.duration} minutes</p>
    </article>
  );
}

function LessonList() {
  return (
    <div>
      <LessonCard title="JSX" duration={15} />
      <LessonCard title="Props" duration={20} />
    </div>
  );
}
```

Text values are written in quotes. JavaScript values such as numbers, booleans, arrays, and variables go inside braces.

A common style is to unpack props in the function parameter:

```jsx
function LessonCard({ title, duration }) {
  return (
    <article>
      <h2>{title}</h2>
      <p>{duration} minutes</p>
    </article>
  );
}
```

These two versions receive the same information. The second version is called destructuring. It gives the component direct names for the properties it needs.

Props are read-only from the component's point of view. A `LessonCard` should display its `title`; it should not try to change the parent's title value. When information needs to change, the owner of that information should keep it in state and pass the current value down as a prop.

### Optional props and fallback values

A component can choose a fallback when a prop is missing:

```jsx
function UserBadge({ name = "Guest" }) {
  return <p>Signed in as {name}</p>;
}
```

`<UserBadge />` displays `Signed in as Guest`. `<UserBadge name="Mina" />` displays `Signed in as Mina`.

### Pass a component's children

The content placed between an opening and closing component tag is available through the `children` prop:

```jsx
function Notice({ children }) {
  return <aside>{children}</aside>;
}

function Page() {
  return (
    <Notice>
      <strong>Tip:</strong> Review one example before moving on.
    </Notice>
  );
}
```

`children` is useful for wrappers such as panels, cards, and page sections. In later chapters, Chakra UI layout components use this same idea.

## 5. Render a list from data

A list of repeated items should usually come from an array. The JavaScript `map` method transforms each data item into an element.

```jsx
const lessons = [
  { id: "jsx", title: "Understand JSX", done: true },
  { id: "props", title: "Practice props", done: false },
  { id: "state", title: "Learn state", done: false },
];

function LessonList() {
  return (
    <ul>
      {lessons.map((lesson) => (
        <li key={lesson.id}>
          {lesson.title} - {lesson.done ? "Complete" : "Not started"}
        </li>
      ))}
    </ul>
  );
}
```

Each repeated element needs a stable `key`. The key helps React match an item with its previous version when a list changes. A database ID or stable slug is usually a better key than the item's position in the array.

Avoid this when the list can change order or have items inserted or removed:

```jsx
{lessons.map((lesson, index) => (
  <li key={index}>{lesson.title}</li>
))}
```

An index key can cause React to associate the wrong item with existing UI state after the list changes. Use an item's stable identifier when possible.

## 6. Conditional display

Sometimes a page should display different content depending on a value.

Use a conditional expression for two alternatives:

```jsx
function LoginStatus({ signedIn }) {
  return <p>{signedIn ? "Welcome back" : "Please sign in"}</p>;
}
```

Use `&&` when content should appear only when a condition is true:

```jsx
function CartSummary({ itemCount }) {
  return (
    <div>
      <p>Items: {itemCount}</p>
      {itemCount > 0 && <button>Review cart</button>}
    </div>
  );
}
```

Be careful with a number before `&&`. When `itemCount` is zero, the expression `itemCount && <button>` evaluates to zero, and React can display that zero. Write a clear comparison such as `itemCount > 0 && ...`.

## 7. State remembers changing values

A normal local variable is created again when a component renders. Changing it does not tell React to update the screen. State is information React remembers between renders.

```jsx
import { useState } from "react";

function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <button onClick={() => setLikes(likes + 1)}>
      Likes: {likes}
    </button>
  );
}
```

`useState(0)` creates a state value that starts at zero. The call returns two things:

1. `likes`, the current value.
2. `setLikes`, a function that asks React to store a new value and render the component again.

The setter does not directly change the current `likes` variable. It schedules a render in which `likes` has the new value.

When the next value depends on the previous value, use the updater form. It is reliable even when React groups several updates together:

```jsx
function LikeButton() {
  const [likes, setLikes] = useState(0);

  function addThreeLikes() {
    setLikes((currentLikes) => currentLikes + 1);
    setLikes((currentLikes) => currentLikes + 1);
    setLikes((currentLikes) => currentLikes + 1);
  }

  return <button onClick={addThreeLikes}>Likes: {likes}</button>;
}
```

Each updater receives the latest queued value. Clicking once adds three.

## 8. Handle events

Event handlers respond to actions such as a click or typing in a field. In JSX, pass a function to the event prop. Do not call the function while rendering.

```jsx
function SaveButton() {
  function handleSave() {
    console.log("Saved");
  }

  return <button onClick={handleSave}>Save</button>;
}
```

Correct: `onClick={handleSave}`. This passes the function for later.

Usually incorrect: `onClick={handleSave()}`. This calls the function immediately while the component renders.

For a small one-line action, an inline function is fine:

```jsx
<button onClick={() => console.log("Opened")}>Open</button>
```

A named handler becomes clearer when it has multiple steps or is reused.

## 9. Controlled text input

A controlled input gets its displayed value from React state. Every change updates that state.

```jsx
import { useState } from "react";

function NameForm() {
  const [name, setName] = useState("");

  return (
    <label>
      Your name
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
      />
      <p>Hello, {name || "learner"}!</p>
    </label>
  );
}
```

The `value` prop keeps the input in sync with `name`. The `onChange` handler reads the new text from `event.target.value` and stores it. A text input's value is a string, even if the user types digits.

## 10. Keep state in the component that owns the interaction

If a parent and child both need a value, keep the state in their nearest shared parent and pass the value and event handler as props. This pattern is often called lifting state up.

```jsx
import { useState } from "react";

function CounterDisplay({ count }) {
  return <p>Current count: {count}</p>;
}

function CounterControls({ onIncrease, onDecrease }) {
  return (
    <div>
      <button onClick={onDecrease}>-</button>
      <button onClick={onIncrease}>+</button>
    </div>
  );
}

function CounterPanel() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <CounterDisplay count={count} />
      <CounterControls
        onIncrease={() => setCount((value) => value + 1)}
        onDecrease={() => setCount((value) => value - 1)}
      />
    </section>
  );
}
```

`CounterPanel` owns the count because it coordinates the display and the controls. The children receive information and actions through props.

## 11. Common beginner mistakes

- **Changing a local variable and expecting the screen to update:** store changing interface data in state.
- **Changing props inside a child:** ask the owner to update the value by passing a callback.
- **Calling an event handler during render:** pass its function, for example `onClick={handleClick}`.
- **Forgetting a list key:** use a stable ID for each repeated element.
- **Writing `class` in JSX:** use `className`.
- **Returning sibling JSX elements with no wrapper:** wrap them in a parent or fragment.
- **Using a changing array index as a key:** use a stable identifier from the data.
- **Expecting a state setter to change the value immediately in the same line:** state updates lead to a later render.

## Exercises with answers

### Exercise 1: Identify the component

Given this code, name the two components and say which one includes the other.

```jsx
function Header() {
  return <h1>My courses</h1>;
}

function App() {
  return <Header />;
}
```

**Answer:** The components are `Header` and `App`. `App` includes and renders `Header`.

### Exercise 2: Find the JSX issue

What needs to change here?

```jsx
function Label() {
  return <label for="email">Email</label>;
}
```

**Answer:** JSX uses `htmlFor`:

```jsx
function Label() {
  return <label htmlFor="email">Email</label>;
}
```

### Exercise 3: Predict the rendered result

What will this display?

```jsx
function Score({ points = 5 }) {
  return <p>Points: {points + 2}</p>;
}
```

**Answer:** `<Score />` displays `Points: 7`. `<Score points={10} />` displays `Points: 12`.

### Exercise 4: Add a list key

Fix the list so every row has a stable key.

```jsx
const colors = [
  { id: "red", name: "Red" },
  { id: "blue", name: "Blue" },
];

function ColorList() {
  return <ul>{colors.map((color) => <li>{color.name}</li>)}</ul>;
}
```

**Answer:** Use `color.id`:

```jsx
function ColorList() {
  return (
    <ul>
      {colors.map((color) => (
        <li key={color.id}>{color.name}</li>
      ))}
    </ul>
  );
}
```

### Exercise 5: Choose state or props

A reusable `ProfileName` displays a person's name. The page owns the name and can change it after a form is submitted. Should `ProfileName` own the name or receive it?

**Answer:** The page should own the changing name in state and pass the current name to `ProfileName` as a prop. This keeps one source of truth and makes the display component reusable.

### Exercise 6: Fix the event handler

Why does the following code run the handler while rendering, and how should it be fixed?

```jsx
<button onClick={saveNote()}>Save</button>
```

**Answer:** Parentheses call `saveNote` immediately. Pass the function instead:

```jsx
<button onClick={saveNote}>Save</button>
```

## Coding challenge: Build a reading tracker

Create a small reading tracker. It should display a book title, let a learner add one page at a time, and show a completion message after 10 pages. Here is one complete solution:

```jsx
import { useState } from "react";

function ReadingTracker() {
  const [pagesRead, setPagesRead] = useState(0);
  const goal = 10;
  const complete = pagesRead >= goal;

  function readOnePage() {
    setPagesRead((currentPages) => Math.min(currentPages + 1, goal));
  }

  function restart() {
    setPagesRead(0);
  }

  return (
    <section>
      <h1>My first React book</h1>
      <p>Pages read: {pagesRead} of {goal}</p>
      <progress value={pagesRead} max={goal} />
      <p>{complete ? "Goal complete. Great work!" : `${goal - pagesRead} pages to go.`}</p>
      <button onClick={readOnePage} disabled={complete}>Read one page</button>
      <button onClick={restart} disabled={pagesRead === 0}>Start again</button>
    </section>
  );
}
```

The state value is the current number of pages. The functional updater uses the latest count. `Math.min` prevents the value from going past the goal. The button is disabled when the goal is reached, and the second button resets the tracker.

## Key takeaways

- JSX describes the interface returned by a React component.
- Props pass read-only information from a parent to a child.
- State stores information that changes over time and causes a new render when updated.
- Event handlers connect user actions to state updates.
- Lists need stable keys, and shared state belongs in the nearest common parent.

## Quick self-check

1. Which JSX syntax inserts a JavaScript expression? **Answer:** Curly braces, such as `{name}`.
2. What is a prop? **Answer:** An input passed into a component by its parent.
3. What should you call to update state? **Answer:** The setter returned by `useState`.
4. Why does a list item need a key? **Answer:** So React can identify that item consistently when the list changes.
5. In Chakra UI, where will these React ideas be used? **Answer:** Chakra components are rendered in JSX, receive props, and can respond to state and event handlers just like other React components.
