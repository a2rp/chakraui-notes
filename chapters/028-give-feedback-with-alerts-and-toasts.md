# Chapter 028 - Give Feedback with Alerts and Toasts

## What you will learn

Feedback tells people what happened after an action. An alert is visible content that remains in the page. A toast is a temporary message that appears briefly, often after an action succeeds. Choose the pattern based on how important and persistent the message needs to be.

## 1. Use an alert for a persistent message

```tsx
import { Alert } from "@chakra-ui/react";

function SavedAlert() {
  return (
    <Alert.Root status="success" variant="subtle">
      <Alert.Indicator />
      <Alert.Content>
        <Alert.Title>Changes saved</Alert.Title>
        <Alert.Description>Your course settings are up to date.</Alert.Description>
      </Alert.Content>
    </Alert.Root>
  );
}
```

An alert stays in the content until the page changes or the user dismisses it. Use it for important status or instructions that should remain available.

## 2. Choose an alert status

```tsx
<Alert.Root status="info"><Alert.Indicator /><Alert.Content><Alert.Title>Tip</Alert.Title><Alert.Description>Save your notes after each lesson.</Alert.Description></Alert.Content></Alert.Root>
<Alert.Root status="warning"><Alert.Indicator /><Alert.Content><Alert.Title>Review required</Alert.Title><Alert.Description>Some course details are incomplete.</Alert.Description></Alert.Content></Alert.Root>
<Alert.Root status="error"><Alert.Indicator /><Alert.Content><Alert.Title>Could not save</Alert.Title><Alert.Description>Check your connection and try again.</Alert.Description></Alert.Content></Alert.Root>
```

Use clear words as well as status color and icon. An alert should explain the condition and, when useful, the next action.

## 3. Use a toast for brief confirmation

A toast is appropriate for a short confirmation such as “Draft saved.” A common project setup creates a toaster helper and renders a `Toaster` component once near the application root. The generated helper may look similar to this:

```tsx
// components/ui/toaster.tsx
import { Toaster as ChakraToaster, createToaster } from "@chakra-ui/react";

export const toaster = createToaster({ placement: "top-end" });

export function Toaster() {
  return <ChakraToaster toaster={toaster} />;
}
```

Render `<Toaster />` once inside the app provider. Then trigger feedback from an event handler:

```tsx
import { toaster } from "./components/ui/toaster";

function SaveButton() {
  return (
    <Button onClick={() => toaster.create({
      title: "Draft saved",
      description: "Your latest changes are stored.",
      type: "success",
    })}>
      Save draft
    </Button>
  );
}
```

A toast is not a replacement for a page-level error that must remain visible. Do not put critical instructions only in a message that disappears quickly.

## 4. Match feedback to the action

```tsx
async function saveSettings() {
  try {
    await saveToServer();
    toaster.create({ title: "Settings saved", type: "success" });
  } catch {
    toaster.create({
      title: "Settings were not saved",
      description: "Try again. Your current values are still on this page.",
      type: "error",
    });
  }
}
```

Only show success after the action succeeds. If it fails, explain the failure and what the user can do. Keep the form values available so a retry is possible.

## 5. Avoid notification overload

A toast should be concise, relevant, and limited to events that deserve confirmation. Do not show multiple messages for one click or repeat success feedback for every small background update. Use a persistent inline status if the result is important or needs ongoing attention.

## 6. Accessibility and timing

Feedback should be perceivable without relying on color alone. Alerts often have appropriate semantics built in. Toasts should be announced in a helpful way and remain available long enough to read. If a toast includes an action, give that action an understandable name and do not make it the only way to recover from a failure.

## Common mistakes

- **Using a toast for a serious persistent error:** show an inline alert as well.
- **Showing success before a request finishes:** wait for the successful result.
- **Only showing a color or icon:** include text that explains the state.
- **Rendering many independent toaster roots:** render one shared toaster for the application.
- **Using long paragraphs in a toast:** keep the message short and move details into the page.
- **Making a toast the only record of an important result:** show durable feedback in the content too.

## Exercises with answers

### Exercise 1: Alert or toast?

A validation error must remain visible until a form field is corrected. Which pattern fits?

**Answer:** An inline field error or persistent alert, not a short-lived toast alone.

### Exercise 2: Brief confirmation

A draft saved successfully. Which pattern can confirm the action briefly?

**Answer:** A toast such as “Draft saved.”

### Exercise 3: Failure timing

When should a success toast appear for a server save?

**Answer:** After the save operation confirms success.

### Exercise 4: Accessible meaning

Why should a warning include text and not only an orange icon?

**Answer:** Text gives the meaning to people who cannot perceive the color or recognize the icon.

### Exercise 5: Toaster placement

Where should the shared toaster component usually be rendered?

**Answer:** Once near the application root, inside the provider context.

## Coding challenge: Give correct save feedback

Create a save handler that shows a success toast only after the request succeeds and an error toast if it throws. Solution:

```tsx
async function handleSave() {
  try {
    await saveSettings();
    toaster.create({ title: "Settings saved", type: "success" });
  } catch {
    toaster.create({
      title: "Could not save settings",
      description: "Try again. Your edits are still available.",
      type: "error",
    });
  }
}
```

Connect it to `<Button onClick={handleSave}>Save settings</Button>`. Render the shared `<Toaster />` once. Test the success and failure paths and keep a persistent form-level error when the user needs more detail.

## Key takeaways

- Alerts persist in the page; toasts provide brief feedback.
- Match message type and duration to the importance of the event.
- Show success only after success and provide actionable failure feedback.
- Use text as well as color or icons.
- Render one shared toaster and do not hide important information in transient messages.
