# Chapter 023 - Use Checkboxes, Radio Groups, and Switches

## What you will learn

Checkboxes, radio groups, and switches all collect choices, but they communicate different behavior. A checkbox is for an independent choice, a radio group is for one choice from a set, and a switch is for turning a setting on or off. Selecting the right control makes a form easier to understand.

## 1. Use one checkbox for an independent option

```tsx
import { Checkbox } from "@chakra-ui/react";

function ReminderOption() {
  return (
    <Checkbox.Root>
      <Checkbox.HiddenInput name="reminders" />
      <Checkbox.Control />
      <Checkbox.Label>Email me a weekly reminder</Checkbox.Label>
    </Checkbox.Root>
  );
}
```

A checkbox can be checked or unchecked independently of other choices. It works well for an optional setting or an agreement that must be acknowledged.

## 2. Use a checkbox group for multiple choices

```tsx
import { Checkbox, Stack } from "@chakra-ui/react";

function TopicChoices() {
  return (
    <Stack>
      <Checkbox.Root name="topics" value="layout">
        <Checkbox.HiddenInput />
        <Checkbox.Control />
        <Checkbox.Label>Layout</Checkbox.Label>
      </Checkbox.Root>
      <Checkbox.Root name="topics" value="forms">
        <Checkbox.HiddenInput />
        <Checkbox.Control />
        <Checkbox.Label>Forms</Checkbox.Label>
      </Checkbox.Root>
      <Checkbox.Root name="topics" value="accessibility">
        <Checkbox.HiddenInput />
        <Checkbox.Control />
        <Checkbox.Label>Accessibility</Checkbox.Label>
      </Checkbox.Root>
    </Stack>
  );
}
```

Several checkboxes can be selected because each choice is independent. For a controlled group with React state, store the selected values as an array and update the array when a choice changes. Use the group's documented checked and change props for your installed Chakra version.

## 3. Use radio buttons for one choice

A radio group communicates that only one option can be active:

```tsx
import { RadioGroup, Stack } from "@chakra-ui/react";

function DifficultyChoice() {
  return (
    <RadioGroup.Root name="difficulty" defaultValue="beginner">
      <Stack>
        <RadioGroup.Item value="beginner">
          <RadioGroup.ItemHiddenInput />
          <RadioGroup.ItemIndicator />
          <RadioGroup.ItemText>Beginner</RadioGroup.ItemText>
        </RadioGroup.Item>
        <RadioGroup.Item value="intermediate">
          <RadioGroup.ItemHiddenInput />
          <RadioGroup.ItemIndicator />
          <RadioGroup.ItemText>Intermediate</RadioGroup.ItemText>
        </RadioGroup.Item>
        <RadioGroup.Item value="advanced">
          <RadioGroup.ItemHiddenInput />
          <RadioGroup.ItemIndicator />
          <RadioGroup.ItemText>Advanced</RadioGroup.ItemText>
        </RadioGroup.Item>
      </Stack>
    </RadioGroup.Root>
  );
}
```

The group has one name and each choice has a unique value. Keyboard users can move through the set according to radio group behavior.

## 4. Use a switch for a setting

```tsx
import { Switch } from "@chakra-ui/react";

function DarkModeSetting() {
  return (
    <Switch.Root>
      <Switch.HiddenInput name="darkMode" />
      <Switch.Control>
        <Switch.Thumb />
      </Switch.Control>
      <Switch.Label>Use dark appearance</Switch.Label>
    </Switch.Root>
  );
}
```

A switch is a good fit for a setting that takes effect immediately, such as enabling notifications. For a choice that is part of a form submission and can be considered before saving, a checkbox may be more familiar. The label should state what the setting does.

## 5. Connect a checkbox to state

```tsx
import { useState } from "react";
import { Checkbox, Text } from "@chakra-ui/react";

function ConsentCheckbox() {
  const [accepted, setAccepted] = useState(false);

  return (
    <>
      <Checkbox.Root checked={accepted} onCheckedChange={(details) => setAccepted(details.checked === true)}>
        <Checkbox.HiddenInput />
        <Checkbox.Control />
        <Checkbox.Label>I agree to the course rules</Checkbox.Label>
      </Checkbox.Root>
      <Text>{accepted ? "Ready to continue" : "Please review the rules"}</Text>
    </>
  );
}
```

The checked value may be boolean or an indeterminate state in some patterns. This example converts the change into a simple boolean because the consent choice has two states.

## 6. Make radio choices controlled

```tsx
import { useState } from "react";
import { RadioGroup } from "@chakra-ui/react";

function PaceChoice() {
  const [pace, setPace] = useState("steady");

  return (
    <RadioGroup.Root value={pace} onValueChange={(details) => setPace(details.value)}>
      <RadioGroup.Item value="steady">
        <RadioGroup.ItemHiddenInput />
        <RadioGroup.ItemIndicator />
        <RadioGroup.ItemText>Steady pace</RadioGroup.ItemText>
      </RadioGroup.Item>
      <RadioGroup.Item value="intensive">
        <RadioGroup.ItemHiddenInput />
        <RadioGroup.ItemIndicator />
        <RadioGroup.ItemText>Intensive pace</RadioGroup.ItemText>
      </RadioGroup.Item>
    </RadioGroup.Root>
  );
}
```

`value` is the selected option. `onValueChange` receives a details object; its `value` property is stored in state. Check the types for the installed version if a handler signature differs.

## 7. Use a field label for a group

When several choices answer one question, provide a group label and optional help text. Keep each choice label connected to its input. A fieldset and legend can communicate a group in native form semantics; Chakra's field and group patterns can help compose these parts.

```tsx
<Field.Root>
  <Field.Label>Preferred study time</Field.Label>
  <RadioGroup.Root name="studyTime" defaultValue="morning">
    {/* radio items */}
  </RadioGroup.Root>
  <Field.HelperText>Choose one time of day.</Field.HelperText>
</Field.Root>
```

Ensure the group is announced as one question and each option remains understandable by itself.

## 8. Common mistakes

- **Using radio buttons when multiple selections are allowed:** use checkboxes instead.
- **Using a switch for a multi-option decision:** a switch only represents on or off.
- **Missing labels:** every control needs a clear name.
- **Using vague labels like “Enable”:** describe what will be enabled.
- **Submitting the value visually shown but not stored:** connect controlled state or form names correctly.
- **Treating an indeterminate checkbox as an ordinary boolean without deciding behavior:** explicitly handle the state you need.

## Exercises with answers

### Exercise 1: Choose the control

A learner can select any number of topics to study. Which control should each topic use?

**Answer:** Checkboxes, because choices are independent and multiple options may be selected.

### Exercise 2: Choose one option

A learner must choose exactly one difficulty from three levels. Which control is suitable?

**Answer:** A radio group.

### Exercise 3: Choose an immediate setting

A setting enables or disables weekly notifications immediately. Which control is suitable?

**Answer:** A switch, with a clear label such as “Send weekly notifications.”

### Exercise 4: Label an agreement

What should the checkbox label say instead of a vague “Agree”?

**Answer:** A clear statement such as “I agree to the course rules.”

### Exercise 5: Store selected checkboxes

What general kind of state stores several selected independent choices?

**Answer:** An array of selected values, for example `string[]`.

## Coding challenge: Build a course preference form

Create a controlled difficulty radio group and a notification switch. Example solution:

```tsx
function Preferences() {
  const [difficulty, setDifficulty] = useState("beginner");
  const [notifications, setNotifications] = useState(false);

  return (
    <Stack gap="5">
      <Field.Root>
        <Field.Label>Difficulty</Field.Label>
        <RadioGroup.Root value={difficulty} onValueChange={(details) => setDifficulty(details.value)}>
          {[
            ["beginner", "Beginner"],
            ["intermediate", "Intermediate"],
            ["advanced", "Advanced"],
          ].map(([value, label]) => (
            <RadioGroup.Item key={value} value={value}>
              <RadioGroup.ItemHiddenInput />
              <RadioGroup.ItemIndicator />
              <RadioGroup.ItemText>{label}</RadioGroup.ItemText>
            </RadioGroup.Item>
          ))}
        </RadioGroup.Root>
      </Field.Root>
      <Switch.Root checked={notifications} onCheckedChange={(details) => setNotifications(details.checked)}>
        <Switch.HiddenInput />
        <Switch.Control><Switch.Thumb /></Switch.Control>
        <Switch.Label>Send weekly notifications</Switch.Label>
      </Switch.Root>
      <Text>Selected level: {difficulty}; notifications: {notifications ? "on" : "off"}</Text>
    </Stack>
  );
}
```

Import `useState`, `Stack`, `Field`, `RadioGroup`, `Switch`, and `Text`. Add stable keys to the mapped radio choices. Verify that the radio group allows only one value and the switch toggles independently.

## Key takeaways

- Checkboxes represent independent choices.
- Radio groups represent one choice from a set.
- Switches represent on/off settings.
- Every control needs a clear label and correct state handling.
- Use typed controlled values when the rest of the interface depends on a choice.
