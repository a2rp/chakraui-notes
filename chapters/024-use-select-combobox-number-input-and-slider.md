# Chapter 024 - Use Select, Combobox, Number Input, and Slider

## What you will learn

These controls let a learner choose from options or enter a bounded value. A native select is compact and familiar. A combobox lets someone search a collection. A number input is for numeric quantities. A slider is useful when choosing an approximate value from a range.

## 1. Native select

For a small fixed set of options, use `NativeSelect`:

```tsx
import { Field, NativeSelect } from "@chakra-ui/react";

function CourseSelect() {
  return (
    <Field.Root>
      <Field.Label>Choose a course</Field.Label>
      <NativeSelect.Root>
        <NativeSelect.Field name="course" defaultValue="react">
          <option value="react">React basics</option>
          <option value="layout">Layout practice</option>
          <option value="forms">Accessible forms</option>
        </NativeSelect.Field>
        <NativeSelect.Indicator />
      </NativeSelect.Root>
    </Field.Root>
  );
}
```

Use a clear initial prompt when no value should be selected. Provide a meaningful label, and make sure the option text is clear without relying on its position.

## 2. Control the selected value

```tsx
function CourseSelect() {
  const [course, setCourse] = useState("react");

  return (
    <NativeSelect.Root>
      <NativeSelect.Field value={course} onChange={(event) => setCourse(event.target.value)}>
        <option value="react">React basics</option>
        <option value="layout">Layout practice</option>
      </NativeSelect.Field>
      <NativeSelect.Indicator />
    </NativeSelect.Root>
  );
}
```

Controlled select state is useful when another part of the interface should immediately respond to a selection.

## 3. Searchable combobox

A combobox combines a text field with a selectable, filterable list. It is helpful when a list is long enough that typing narrows the choices. Chakra's collection utilities manage option data and matching.

```tsx
import { Combobox, Portal, useFilter, useListCollection } from "@chakra-ui/react";

const frameworks = [
  { label: "React", value: "react" },
  { label: "Angular", value: "angular" },
  { label: "Vue", value: "vue" },
];

function FrameworkCombobox() {
  const { contains } = useFilter({ sensitivity: "base" });
  const { collection, filter } = useListCollection({
    initialItems: frameworks,
    filter: contains,
  });

  return (
    <Combobox.Root
      collection={collection}
      onInputValueChange={(event) => filter(event.inputValue)}
    >
      <Combobox.Label>Choose a framework</Combobox.Label>
      <Combobox.Control>
        <Combobox.Input placeholder="Type to search" />
        <Combobox.IndicatorGroup>
          <Combobox.ClearTrigger />
          <Combobox.Trigger />
        </Combobox.IndicatorGroup>
      </Combobox.Control>
      <Portal>
        <Combobox.Positioner>
          <Combobox.Content>
            <Combobox.Empty>No matching options</Combobox.Empty>
            {collection.items.map((item) => (
              <Combobox.Item key={item.value} item={item}>
                {item.label}
                <Combobox.ItemIndicator />
              </Combobox.Item>
            ))}
          </Combobox.Content>
        </Combobox.Positioner>
      </Portal>
    </Combobox.Root>
  );
}
```

The `contains` filter performs a case-insensitive contains match. The collection provides the current filtered items. The popup is rendered through a portal so it can appear above surrounding layout. Use a combobox only when search improves the choice experience; a small list may be simpler as a native select.

## 4. Number input with limits

```tsx
import { NumberInput } from "@chakra-ui/react";

function StudyMinutes() {
  return (
    <NumberInput.Root min={5} max={120} step={5} defaultValue="30">
      <NumberInput.Label>Study minutes</NumberInput.Label>
      <NumberInput.Control>
        <NumberInput.IncrementTrigger />
        <NumberInput.DecrementTrigger />
      </NumberInput.Control>
      <NumberInput.Input />
    </NumberInput.Root>
  );
}
```

`min`, `max`, and `step` define useful bounds and increments. A user may type directly or use the step controls. Validate the value before saving because UI constraints are not a substitute for server validation.

## 5. Slider for a range

```tsx
import { Slider } from "@chakra-ui/react";

function VolumeSlider() {
  return (
    <Slider.Root min={0} max={100} step={1} defaultValue={[40]} aria-label="Volume">
      <Slider.Label>Volume</Slider.Label>
      <Slider.ValueText />
      <Slider.Control>
        <Slider.Track>
          <Slider.Range />
        </Slider.Track>
        <Slider.Thumb index={0}>
          <Slider.HiddenInput />
        </Slider.Thumb>
      </Slider.Control>
    </Slider.Root>
  );
}
```

A slider is useful for a continuous or approximate value, such as volume. For an exact value, pair it with a number input or show the current value. The `value` API uses an array because a slider can also represent a range with two thumbs.

## 6. Keep slider and number input synchronized

```tsx
function AdjustableMinutes() {
  const [minutes, setMinutes] = useState([30]);

  return (
    <Stack gap="4">
      <NumberInput.Root
        min={5}
        max={120}
        step={5}
        value={String(minutes[0])}
        onValueChange={(details) => setMinutes([Number(details.value) || 5])}
      >
        <NumberInput.Label>Minutes</NumberInput.Label>
        <NumberInput.Input />
        <NumberInput.Control>
          <NumberInput.IncrementTrigger />
          <NumberInput.DecrementTrigger />
        </NumberInput.Control>
      </NumberInput.Root>
      <Slider.Root
        min={5}
        max={120}
        step={5}
        value={minutes}
        onValueChange={(details) => setMinutes(details.value)}
        aria-label="Study minutes"
      >
        <Slider.Control>
          <Slider.Track><Slider.Range /></Slider.Track>
          <Slider.Thumb index={0}><Slider.HiddenInput /></Slider.Thumb>
        </Slider.Control>
      </Slider.Root>
      <Text>Selected: {minutes[0]} minutes</Text>
    </Stack>
  );
}
```

This pattern uses one state value for both controls. In a production form, carefully handle empty or partially typed numeric input so the field does not jump unexpectedly. Validate and clamp the final value to the allowed range.

## 7. Choose the right control

- **Native select:** a short predefined list.
- **Combobox:** many options that benefit from search.
- **Number input:** an exact numeric value.
- **Slider:** an approximate value on a bounded scale.

Do not choose a slider for an account ID or exact quantity when typing is easier. Do not build a custom searchable picker for a list of only two options unless it solves a real problem.

## Exercises with answers

### Exercise 1: Small fixed options

A learner chooses one of three course levels. Which control is a simple fit?

**Answer:** A native select, or radio group when all options should be visible. Use the simpler choice for the context.

### Exercise 2: Large searchable list

A user must select a country from a long list. Which control can filter as they type?

**Answer:** A combobox.

### Exercise 3: Exact number

A learner must enter exactly 45 minutes. Which control is more precise than dragging?

**Answer:** A number input.

### Exercise 4: Approximate range

A user adjusts playback volume from zero to one hundred. Which control is natural?

**Answer:** A slider, with its current value made available.

### Exercise 5: Explain limits

Why should the application validate `min` and `max` values again before saving?

**Answer:** Client-side controls can be changed or bypassed. The application or server must enforce important constraints.

## Coding challenge: Create a study duration setting

Provide both a number input and slider for a 5 to 120 minute study duration, in five-minute steps. Show the selected value. The synchronized solution in Section 6 meets the challenge. Test the minimum, maximum, typed input, and slider changes. If your installed package version uses a different event detail shape, use the corresponding TypeScript signature from that package and keep one shared state value.

## Key takeaways

- Select is for fixed choices, combobox is for searchable choices, number input is for exact quantities, and slider is for ranges.
- Label every control and explain its bounds.
- Keep related controls synchronized through one state value.
- Test keyboard interaction and empty or boundary values.
- Validate important values when submitting data.
