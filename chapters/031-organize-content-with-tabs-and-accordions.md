# Chapter 031 - Organize Content with Tabs and Accordions

## What you will learn

Tabs and accordions reveal one part of a larger set of content at a time. Tabs switch between related panels. Accordions expand and collapse sections, often within a long page. This chapter shows how to use both and how to decide which one fits.

## 1. Use tabs for sibling views

Tabs are useful when a user switches between related views in the same context:

```tsx
import { Tabs } from "@chakra-ui/react";

function CourseTabs() {
  return (
    <Tabs.Root defaultValue="overview">
      <Tabs.List>
        <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
        <Tabs.Trigger value="lessons">Lessons</Tabs.Trigger>
        <Tabs.Trigger value="resources">Resources</Tabs.Trigger>
        <Tabs.Indicator />
      </Tabs.List>
      <Tabs.Content value="overview">Course summary and goals.</Tabs.Content>
      <Tabs.Content value="lessons">The lesson list appears here.</Tabs.Content>
      <Tabs.Content value="resources">Practice files and notes appear here.</Tabs.Content>
    </Tabs.Root>
  );
}
```

Each trigger value matches a content value. The first selected tab can be set with `defaultValue`. Use `value` and `onValueChange` for controlled tabs when another part of the page needs the selected value.

## 2. Controlled tabs

```tsx
function ControlledTabs() {
  const [tab, setTab] = useState("overview");

  return (
    <Tabs.Root value={tab} onValueChange={(details) => setTab(details.value)}>
      <Tabs.List>
        <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
        <Tabs.Trigger value="activity">Activity</Tabs.Trigger>
      </Tabs.List>
      <Tabs.Content value="overview">Overview content</Tabs.Content>
      <Tabs.Content value="activity">Activity content</Tabs.Content>
      <Text>Selected view: {tab}</Text>
    </Tabs.Root>
  );
}
```

Controlled state is helpful when a URL, filter, or other UI must stay synchronized with the selected panel.

## 3. Use an accordion for expandable sections

```tsx
import { Accordion } from "@chakra-ui/react";

function HelpAccordion() {
  return (
    <Accordion.Root collapsible defaultValue={["account"]}>
      <Accordion.Item value="account">
        <Accordion.ItemTrigger>
          <Accordion.ItemText>How do I update my account?</Accordion.ItemText>
          <Accordion.ItemIndicator />
        </Accordion.ItemTrigger>
        <Accordion.ItemContent>
          <Accordion.ItemBody>Open your profile settings and edit the account fields.</Accordion.ItemBody>
        </Accordion.ItemContent>
      </Accordion.Item>
      <Accordion.Item value="progress">
        <Accordion.ItemTrigger>
          <Accordion.ItemText>Where can I see my progress?</Accordion.ItemText>
          <Accordion.ItemIndicator />
        </Accordion.ItemTrigger>
        <Accordion.ItemContent>
          <Accordion.ItemBody>Your course dashboard shows completed and remaining lessons.</Accordion.ItemBody>
        </Accordion.ItemContent>
      </Accordion.Item>
    </Accordion.Root>
  );
}
```

Each item needs a unique `value`. `collapsible` allows an open item to close when it is selected again. The selected values are an array so the component can support more than one open item.

## 4. Decide between tabs and accordion

Use tabs when the user is comparing or switching between a few related panels. Use an accordion when the page is a vertically organized set of questions or details that can be opened independently.

Consider the amount of content and screen width. A long row of tabs may not fit on a phone. An accordion can be easier to scan in a narrow column, but it may require more scrolling to compare panels.

## 5. Keep labels meaningful

A tab label should describe the panel content, such as “Overview” or “Lessons.” Accordion triggers should read like a question or a clear section heading. Avoid labels such as “Tab 1” and “More.”

## 6. Accessibility and keyboard behavior

Use the component's built-in semantics and keyboard interactions. Ensure every panel has a matching trigger and that values are unique. Do not replace the trigger with a generic clickable box. If tabs are dynamically removed or disabled, verify that keyboard focus moves to a useful remaining control.

## 7. Common mistakes

- **Mismatched tab values:** each content value must match a trigger value.
- **Duplicate accordion values:** every item value should be unique.
- **Too many tabs:** use navigation, a menu, or page structure for a large set.
- **Hiding essential content without context:** tell users what can be expanded.
- **Using accordion for navigation:** use links when the user is moving to another route.
- **Making tab names vague:** labels should preview the panel's subject.

## Exercises with answers

### Exercise 1: Choose a component

A course page has Overview, Lessons, and Resources panels, with only one visible at a time. Which component fits?

**Answer:** Tabs.

### Exercise 2: Choose a component

A help page has several independent questions that can expand. Which component fits?

**Answer:** An accordion.

### Exercise 3: Match values

If a trigger has `value="billing"`, what should its panel use?

**Answer:** `value="billing"` as well.

### Exercise 4: Allow several open sections

What should be considered when configuring an accordion where several answers may stay open?

**Answer:** Enable multiple open values according to the component's supported behavior and store selected values as an array.

### Exercise 5: Navigation or disclosure

A control opens another page. Should it be a tab or a link?

**Answer:** A link, because the user navigates to another location.

## Coding challenge: Build a course FAQ

Create three accordion items with unique values and useful answers. Example:

```tsx
const questions = [
  { value: "start", question: "Where should I begin?", answer: "Start with the overview and complete one lesson at a time." },
  { value: "save", question: "How do I save notes?", answer: "Use the save action after editing your lesson notes." },
  { value: "progress", question: "How is progress counted?", answer: "A lesson is counted after it is marked complete." },
];

function CourseFaq() {
  return (
    <Accordion.Root collapsible>
      {questions.map((item) => (
        <Accordion.Item key={item.value} value={item.value}>
          <Accordion.ItemTrigger>
            <Accordion.ItemText>{item.question}</Accordion.ItemText>
            <Accordion.ItemIndicator />
          </Accordion.ItemTrigger>
          <Accordion.ItemContent>
            <Accordion.ItemBody>{item.answer}</Accordion.ItemBody>
          </Accordion.ItemContent>
        </Accordion.Item>
      ))}
    </Accordion.Root>
  );
}
```

Import `Accordion`. Test expanding and closing items with both keyboard and pointer. Confirm the question text makes sense before the answer is opened.

## Key takeaways

- Tabs switch among related panels; accordions reveal expandable sections.
- Match each tab trigger and panel by value.
- Give accordion items unique values and useful headings.
- Use links for navigation and disclosure components for showing or hiding content.
- Keep the component's built-in keyboard behavior and test it.
