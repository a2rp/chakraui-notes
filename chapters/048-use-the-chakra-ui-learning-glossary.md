# Chapter 048 - Keep a Practical Chakra UI Glossary

This chapter gives plain-language meanings for words used throughout the course. A shared vocabulary makes component examples easier to read and helps you explain how an interface works.

## 1. React and TypeScript words

- **React**: A library for building interfaces from reusable pieces called components.
- **Component**: A function or class that describes part of an interface. In modern React, a function component is common.
- **JSX**: A syntax that lets JavaScript describe interface elements with tag-like markup.
- **TSX**: A file format that combines TypeScript and JSX. A component returning JSX is usually placed in a `.tsx` file.
- **Props**: Inputs passed from a parent component to a child component. A product card can receive a product as a prop.
- **State**: Data a component remembers between renders. A search box value is often state.
- **Render**: React's process of calculating what interface should appear for the current props and state.
- **Event handler**: A function that responds to an event such as a click or text input.
- **Type**: A description of what shape a value has. A TypeScript type can say that a product has a `name` and `price`.
- **Union type**: A type that accepts one value from a set of options, such as `"all" | "books" | "games"`.

```tsx
type Product = {
  id: number;
  name: string;
  price: number;
};

function ProductName({ product }: { product: Product }) {
  return <span>{product.name}</span>;
}
```

Here, `Product` describes a data shape, `product` is a prop, and `ProductName` is a component.

## 2. Chakra UI building blocks

- **Chakra UI**: A React component system with accessible interface components and styling tools.
- **Provider**: A component near the application root that supplies shared system configuration to descendants.
- **System**: The configuration that defines tokens, recipes, breakpoints, and other styling behavior.
- **Component primitive**: A flexible base component used to build a more specific interface. `Box` is a common layout primitive.
- **Semantic HTML**: HTML elements chosen for their meaning, such as `main`, `nav`, `button`, and `form`.
- **Composition**: Building a larger interface by arranging smaller components together.
- **Compound component**: A group of related components that work together, such as a dialog root, trigger, content, and close trigger.
- **Controlled component**: A component whose important value is supplied by React state and updated through a callback.
- **Uncontrolled component**: A component that keeps its own value internally, with the parent reading it only when needed.

Example of a provider at the application root:

```tsx
import { ChakraProvider, defaultSystem } from "@chakra-ui/react";

export function AppRoot() {
  return (
    <ChakraProvider value={defaultSystem}>
      <App />
    </ChakraProvider>
  );
}
```

The provider makes the configured Chakra system available to components inside `App`.

## 3. Styling vocabulary

- **Style prop**: A component prop used to set a CSS-related value, for example `p={4}` or `color="teal.700"`.
- **CSS property**: A browser styling rule such as `padding`, `display`, or `font-weight`.
- **Design token**: A named reusable value, such as a color, spacing size, font size, or shadow.
- **Token path**: The name used to select a value from a token category, such as `blue.600` or `space.4`.
- **Semantic token**: A token named by purpose, such as `fg.muted` or `bg.subtle`, so its meaning is clearer than a raw color value.
- **Theme**: The collection of design decisions an application uses consistently.
- **Recipe**: A reusable set of component styles, often with variants and sizes.
- **Variant**: A named style choice for a component, such as a solid or outline button.
- **Size**: A named scale option that changes a component's dimensions or typography.
- **Cascade**: The browser's process for deciding which CSS declarations apply when rules overlap.
- **Inheritance**: The passing of some CSS values from a parent element to its descendants.
- **Responsive style**: A style that changes at a selected screen width or breakpoint.
- **Breakpoint**: A named width threshold used to change the layout for different viewport sizes.
- **Pseudo state**: A temporary interaction or condition such as hover, focus, active, or disabled.
- **Layout primitive**: A component mainly used to arrange other components, such as `Stack`, `Flex`, `Grid`, or `Container`.

```tsx
<Stack
  direction={{ base: "column", md: "row" }}
  gap={{ base: 3, md: 6 }}
>
  <Box p="4" bg="blue.50">First panel</Box>
  <Box p="4" bg="purple.50">Second panel</Box>
</Stack>
```

The responsive values use a vertical arrangement at the base size and a row from the `md` breakpoint upward. Confirm token names against the system version used by your project.

## 4. Forms and user interaction

- **Label**: Text that tells a person what value belongs in a form control.
- **Field**: A form building block that connects a label, control, helper text, and error text.
- **Validation**: Checking whether entered data follows rules before accepting it.
- **Validation error**: A clear message that explains what needs correction.
- **Required field**: A field that must have a value before the form can be submitted.
- **Focus**: The current keyboard target. A visible focus indicator helps people navigate without a mouse.
- **Keyboard interaction**: Using keys such as Tab, Enter, Escape, and arrow keys to operate an interface.
- **Accessible name**: The name assistive technology uses to identify a control. A visible label can provide it.
- **Dialog**: A temporary surface that asks the user to focus on a task or decision.
- **Popover**: A small anchored panel that opens near a trigger and can contain interactive content.
- **Tooltip**: A short explanation associated with an element, usually shown on hover or focus.
- **Toast**: A brief message that reports a result without taking over the whole screen.
- **Overlay**: Content placed above the normal page layer, such as a dialog or menu.
- **Portal**: A way to render content elsewhere in the document tree while keeping it connected to its React component.

A label and an error can be associated with an input like this:

```tsx
<Field.Root invalid={hasError}>
  <Field.Label>Email address</Field.Label>
  <Input type="email" value={email} onChange={handleEmailChange} />
  {hasError && <Field.ErrorText>Enter a valid email address.</Field.ErrorText>}
</Field.Root>
```

The exact field and input APIs can vary by Chakra UI version. Use the API style that matches the version in the project's dependencies.

## 5. Responsive design, accessibility, and testing

- **Viewport**: The visible area of the browser window or device screen.
- **Mobile-first**: Starting with a layout for a narrow viewport and then adding changes for wider viewports.
- **Reflow**: Content changing its arrangement to fit a different width without losing information.
- **Accessibility**: Designing an interface so people with different abilities and input methods can use it.
- **Assistive technology**: Software or hardware that helps a person interact with a computer, such as a screen reader.
- **ARIA**: Attributes that provide extra accessibility information when semantic HTML alone is not enough.
- **Contrast**: The difference between foreground and background colors. Strong contrast helps text remain readable.
- **Reduced motion**: A user preference asking applications to limit nonessential animation.
- **Unit test**: A focused test of one component or function.
- **Integration test**: A test that checks how several pieces work together.
- **User-flow test**: A test that follows a realistic task, such as opening a dialog and submitting a form.
- **Regression**: A problem where a change breaks behavior that previously worked.
- **Performance**: How quickly and smoothly an interface responds and renders.
- **Server rendering**: Creating the initial HTML on a server before the browser loads the interactive application.

## 6. Data and application structure

- **Data model**: A description of the information an application stores, such as a `Product` with an identifier, title, and price.
- **Derived data**: A value calculated from existing data, such as filtered products. It usually does not need separate state.
- **Empty state**: Helpful content shown when a list or result has no items.
- **Loading state**: Feedback shown while data is being retrieved or processed.
- **Error state**: Feedback shown when an operation fails.
- **Capstone**: A larger practice project that combines skills from several lessons.
- **Migration**: Moving an application from one major API or system version to another.
- **Compatibility**: Whether a component or configuration works with the versions and tools in a project.

## 7. Small vocabulary check

1. What is a prop?
2. What does state represent?
3. Which is more flexible across color modes: a raw color such as `blue.700`, or a purpose-named semantic token?
4. What is a breakpoint?
5. What is one reason to use a visible label on a text input?
6. What is an empty state?
7. Is filtered product data usually stored separately or calculated from products and the search value?
8. What does a provider do?

### Answers

1. A value passed from a parent component to a child component.
2. Data a component remembers and uses when rendering.
3. A semantic token, because it communicates purpose and can be configured for different modes.
4. A named viewport width threshold where responsive styles can change.
5. It tells people what to enter and can provide the control's accessible name.
6. Helpful interface content shown when there are no results or items.
7. It is usually calculated from the source products and current search value.
8. It supplies shared configuration or context to the components inside it.

## 8. Exercise: classify the term

For each item, choose the best category: React concept, styling concept, interaction concept, or quality concept.

1. `useState`
2. `blue.600`
3. Keyboard focus
4. Regression test
5. A value passed to `<ProductCard product={item} />`
6. A named threshold such as `md`

### Solution

1. React concept. `useState` stores component state.
2. Styling concept. It identifies a color token.
3. Interaction concept. Focus identifies the current keyboard target.
4. Quality concept. It checks whether an existing behavior still works after a change.
5. React concept. `product` is a prop.
6. Styling concept. `md` identifies a responsive breakpoint.

## 9. Coding challenge: show an accessible product summary

Create a component that accepts a product, renders its name and price, and uses semantic markup. The solution uses ordinary React and TypeScript; Chakra layout components can be added around it later.

### Solution

```tsx
type Product = {
  id: string;
  name: string;
  price: number;
};

type ProductSummaryProps = {
  product: Product;
};

function ProductSummary({ product }: ProductSummaryProps) {
  return (
    <article aria-labelledby={`product-${product.id}`}>
      <h2 id={`product-${product.id}`}>{product.name}</h2>
      <p>Price: ${product.price.toFixed(2)}</p>
    </article>
  );
}
```

The `product` value is a prop. The `Product` type documents the data shape. The `article` and heading provide meaningful structure, and `toFixed(2)` displays two digits after the decimal point.

## 10. Key ideas

- Learn the words by connecting each one to code you can see.
- Props carry inputs into a component; state holds values that change over time.
- Tokens, recipes, and semantic names help keep styles consistent.
- Labels, keyboard access, and clear feedback make interactions easier to use.
- API names can differ between major versions, so match examples to your installed version.
