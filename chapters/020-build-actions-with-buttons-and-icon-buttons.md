# Chapter 020 - Build Actions with Buttons and Icon Buttons

## What you will learn

Buttons let users trigger actions such as saving, submitting, opening, or deleting. Chakra UI's `Button` supports visual variants, sizes, palettes, loading states, and disabled behavior. An icon-only button needs an accessible name because the icon may not explain its purpose to assistive technology.

## 1. Create a basic button

```tsx
import { Button } from "@chakra-ui/react";

function SaveAction() {
  return <Button>Save progress</Button>;
}
```

Button text should describe the action. “Save progress” is clearer than “OK” when the user is saving their work.

## 2. Select a variant and palette

```tsx
<Stack direction="row" gap="3">
  <Button colorPalette="teal">Continue</Button>
  <Button colorPalette="teal" variant="outline">Save for later</Button>
  <Button variant="ghost">Cancel</Button>
</Stack>
```

Use a prominent style for the main action and quieter styles for secondary actions. Keep visual treatment consistent across similar actions.

## 3. Choose an appropriate size

```tsx
<Button size="sm">Compact action</Button>
<Button size="md">Standard action</Button>
<Button size="lg">Large action</Button>
```

Use size to suit the context and interaction target. On touch devices, avoid buttons that are difficult to tap. Check the actual rendered dimensions and spacing.

## 4. Button versus link

A button performs an action on the current page. A link navigates to another location.

```tsx
<Button onClick={saveDraft}>Save draft</Button>
<Link href="/courses">Browse courses</Link>
```

Do not use a button for navigation or a link for submitting an action just because they can be styled similarly. Correct semantics provide expected keyboard and browser behavior.

## 5. Disabled buttons

Use `disabled` when an action is currently unavailable:

```tsx
<Button disabled>Submit after completing all required fields</Button>
```

Explain why an action is disabled when the reason may not be obvious. A disabled button cannot be activated, so make sure the user can still discover how to meet the requirement.

## 6. Loading state

When an action is in progress, show that clearly and prevent accidental duplicate submissions:

```tsx
function SaveButton({ saving, onSave }: { saving: boolean; onSave: () => void }) {
  return (
    <Button loading={saving} onClick={onSave} colorPalette="teal">
      Save changes
    </Button>
  );
}
```

The button remains labeled while loading. Connect `saving` to the real request state. Do not leave a permanent loading indicator after a request finishes or fails.

## 7. Icon buttons need an accessible name

An icon-only button needs a label even if the icon looks familiar:

```tsx
import { IconButton } from "@chakra-ui/react";
import { Search } from "lucide-react";

function SearchAction() {
  return (
    <IconButton aria-label="Search lessons" variant="outline">
      <Search />
    </IconButton>
  );
}
```

The icon is the visual symbol. `aria-label` provides a text name for assistive technology. If an icon package is not installed, install and configure the chosen icon set in the project, or use a text button until then.

## 8. Submit forms intentionally

Buttons inside forms default to submit behavior in HTML. Set `type` explicitly when an action should not submit the form:

```tsx
<form onSubmit={handleSubmit}>
  <Button type="submit" colorPalette="teal">Create account</Button>
  <Button type="button" variant="outline" onClick={clearForm}>Clear</Button>
</form>
```

Explicit types make the intent clear and avoid an accidental submission when clicking a helper action.

## 9. A practical action group

```tsx
import { Button, HStack } from "@chakra-ui/react";

function LessonActions({ saving, onSave, onCancel }: {
  saving: boolean;
  onSave: () => void;
  onCancel: () => void;
}) {
  return (
    <HStack gap="3">
      <Button colorPalette="teal" loading={saving} onClick={onSave}>
        Save changes
      </Button>
      <Button variant="outline" onClick={onCancel} disabled={saving}>
        Cancel
      </Button>
    </HStack>
  );
}
```

The group places related actions together. For a mobile interface, allow wrapping or stack the actions if they become crowded.

## Common mistakes

- **Using vague labels:** prefer a specific verb and object such as “Delete draft.”
- **Making navigation a button:** use a link when changing location.
- **Forgetting icon button labels:** provide `aria-label` text that describes the action.
- **Leaving form types implicit:** set `type="submit"` or `type="button"` deliberately.
- **Showing a spinner without state:** connect loading to the actual operation.
- **Using color alone to distinguish destructive action:** include a clear label and confirmation when appropriate.

## Exercises with answers

### Exercise 1: Pick the element

A control saves a form. Should it be a button or a link?

**Answer:** A button, because it performs an action on the current page.

### Exercise 2: Pick the navigation element

A control opens the course list route. What should it be?

**Answer:** A link, because it navigates to another location.

### Exercise 3: Label an icon button

What is missing here?

```tsx
<IconButton><Search /></IconButton>
```

**Answer:** An accessible name, for example `aria-label="Search lessons"`.

### Exercise 4: Avoid accidental submission

A “Clear form” control is inside a form. Which `type` should it use?

**Answer:** `type="button"` so it does not submit the form.

### Exercise 5: Show request progress

What should control a button's loading state?

**Answer:** A state value that reflects whether the action is currently running, such as `loading={saving}`.

## Coding challenge: Build a save action group

Create a primary save button and a secondary cancel button. Disable cancel while saving and show the save button's loading state. One solution:

```tsx
import { Button, HStack } from "@chakra-ui/react";

function SaveActions({ saving, onSave, onCancel }: {
  saving: boolean;
  onSave: () => void;
  onCancel: () => void;
}) {
  return (
    <HStack gap="3" wrap="wrap">
      <Button colorPalette="teal" loading={saving} onClick={onSave}>
        Save changes
      </Button>
      <Button type="button" variant="outline" disabled={saving} onClick={onCancel}>
        Cancel
      </Button>
    </HStack>
  );
}
```

Place the component inside a form and confirm that only the intended submit control submits. If you add an icon-only action, give it an `aria-label`.

## Key takeaways

- Buttons perform actions; links navigate.
- Use clear action labels, suitable variants, and deliberate disabled/loading states.
- Give icon-only buttons accessible names.
- Set form button types explicitly.
- Connect visual state to real interaction state.
