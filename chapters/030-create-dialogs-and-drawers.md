# Chapter 030 - Create Dialogs and Drawers

## What you will learn

Dialogs and drawers present focused content above the current page. A dialog is usually centered and useful for a confirmation or compact task. A drawer slides in from an edge and can provide a larger form or navigation panel. Both need clear titles, close behavior, and keyboard support.

## 1. Build a confirmation dialog

```tsx
import { Button, Dialog, Portal } from "@chakra-ui/react";

function DeleteConfirmation() {
  function deleteDraft() {
    console.log("Draft deleted");
  }

  return (
    <Dialog.Root role="alertdialog">
      <Dialog.Trigger asChild>
        <Button colorPalette="red" variant="outline">Delete draft</Button>
      </Dialog.Trigger>
      <Portal>
        <Dialog.Backdrop />
        <Dialog.Positioner>
          <Dialog.Content>
            <Dialog.CloseTrigger aria-label="Close confirmation" />
            <Dialog.Header>
              <Dialog.Title>Delete this draft?</Dialog.Title>
            </Dialog.Header>
            <Dialog.Body>
              This action removes the draft from your course. You cannot undo it.
            </Dialog.Body>
            <Dialog.Footer>
              <Dialog.ActionTrigger asChild>
                <Button variant="outline">Cancel</Button>
              </Dialog.ActionTrigger>
              <Button colorPalette="red" onClick={deleteDraft}>Delete draft</Button>
            </Dialog.Footer>
          </Dialog.Content>
        </Dialog.Positioner>
      </Portal>
    </Dialog.Root>
  );
}
```

An alert dialog is appropriate when the prompt interrupts the workflow and needs a decision. Make the consequence clear and give a safe cancel action. Use normal dialog semantics for general forms and details.

## 2. Dialog anatomy

- `Dialog.Root` manages open state and interaction behavior.
- `Dialog.Backdrop` dims the page behind the dialog.
- `Dialog.Positioner` controls placement.
- `Dialog.Content` contains the dialog.
- `Dialog.Header`, `Dialog.Title`, `Dialog.Body`, and `Dialog.Footer` organize content.
- `Dialog.CloseTrigger` provides an explicit close control.

The dialog should have a meaningful title or accessible label. Focus should move into the dialog when it opens and return to the trigger when it closes.

## 3. Control the dialog with state

```tsx
function ControlledDialog() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>Edit profile</Button>
      <Dialog.Root open={open} onOpenChange={(details) => setOpen(details.open)}>
        <Portal>
          <Dialog.Backdrop />
          <Dialog.Positioner>
            <Dialog.Content>
              <Dialog.Header><Dialog.Title>Edit profile</Dialog.Title></Dialog.Header>
              <Dialog.Body>Update your name and contact details.</Dialog.Body>
              <Dialog.Footer>
                <Button variant="outline" onClick={() => setOpen(false)}>Cancel</Button>
                <Button colorPalette="teal" onClick={() => setOpen(false)}>Save</Button>
              </Dialog.Footer>
            </Dialog.Content>
          </Dialog.Positioner>
        </Portal>
      </Dialog.Root>
    </>
  );
}
```

Use controlled state when the dialog opens from a separate control or should close after a custom action. A dialog with an internal trigger can use its built-in trigger composition.

## 4. Build a drawer

```tsx
import { Button, Drawer, Field, Input, Portal, Stack } from "@chakra-ui/react";

function CreateCourseDrawer() {
  return (
    <Drawer.Root placement="end" size="md">
      <Drawer.Trigger asChild>
        <Button colorPalette="teal">Create course</Button>
      </Drawer.Trigger>
      <Portal>
        <Drawer.Backdrop />
        <Drawer.Positioner>
          <Drawer.Content>
            <Drawer.CloseTrigger aria-label="Close course form" />
            <Drawer.Header><Drawer.Title>New course</Drawer.Title></Drawer.Header>
            <Drawer.Body>
              <Stack gap="4">
                <Field.Root required>
                  <Field.Label>Course title</Field.Label>
                  <Input name="title" required />
                </Field.Root>
                <Field.Root>
                  <Field.Label>Short summary</Field.Label>
                  <Input name="summary" />
                </Field.Root>
              </Stack>
            </Drawer.Body>
            <Drawer.Footer>
              <Button variant="outline">Cancel</Button>
              <Button colorPalette="teal">Save course</Button>
            </Drawer.Footer>
          </Drawer.Content>
        </Drawer.Positioner>
      </Portal>
    </Drawer.Root>
  );
}
```

A drawer can hold a form or secondary navigation. If the interaction is short and asks for a simple yes/no choice, a compact dialog is often clearer.

## 5. Keep content responsive

Dialog content may need a larger size on a wide screen and a full-screen treatment on small screens. Use supported responsive size values and inspect actual breakpoints. Avoid placing a wide data table in a narrow dialog without a mobile plan.

A drawer can use a bottom placement on a narrow screen if that fits the experience. Keep close and submit controls reachable and do not let the footer cover important form fields.

## 6. Focus and dismissal

Modal dialogs commonly trap focus inside while open, prevent interaction with the page behind, close with Escape, and restore focus to the trigger. Preserve those defaults unless you have a clear reason to change them.

For a destructive confirmation, consider which action should receive initial focus. Choosing the safer action can reduce accidental deletion. Provide a descriptive close button name if it contains only an icon.

## 7. Common mistakes

- **No title:** users need to understand what the overlay is for.
- **No close route:** provide a visible cancel or close action.
- **Dialog for every small hint:** use a tooltip or popover for lighter details.
- **Destructive action without consequence text:** explain what will happen.
- **Focus left behind the overlay:** use modal behavior and verify keyboard focus.
- **Drawer footer hides content:** test scrolling and small viewports.
- **Closing before an async action finishes:** keep the dialog open or show progress until the operation completes.

## Exercises with answers

### Exercise 1: Dialog or drawer?

A user must confirm deleting a draft. Which overlay fits?

**Answer:** A compact alert dialog that names the draft and explains the consequence.

### Exercise 2: Longer form

A new course form has several fields and helpful details. Which overlay may provide more room?

**Answer:** A drawer can provide a larger side panel, although a dedicated page may be better for a very long form.

### Exercise 3: Focus behavior

Where should keyboard focus move when a modal opens?

**Answer:** Into the modal, then return to its trigger when the modal closes.

### Exercise 4: Close button label

What should an icon-only close control have?

**Answer:** A descriptive accessible name such as `aria-label="Close course form"`.

### Exercise 5: Destructive action

What information should appear before confirming deletion?

**Answer:** Which item will be removed and whether the action can be undone, with a clear cancel option.

## Coding challenge: Build an edit profile dialog

Create a dialog with name and email fields and cancel/save actions. One solution structure:

```tsx
<Dialog.Root>
  <Dialog.Trigger asChild><Button>Edit profile</Button></Dialog.Trigger>
  <Portal>
    <Dialog.Backdrop />
    <Dialog.Positioner>
      <Dialog.Content>
        <Dialog.CloseTrigger aria-label="Close profile editor" />
        <Dialog.Header><Dialog.Title>Edit profile</Dialog.Title></Dialog.Header>
        <Dialog.Body>
          <Stack gap="4">
            <Field.Root><Field.Label>Name</Field.Label><Input name="name" autoComplete="name" /></Field.Root>
            <Field.Root><Field.Label>Email</Field.Label><Input name="email" type="email" autoComplete="email" /></Field.Root>
          </Stack>
        </Dialog.Body>
        <Dialog.Footer>
          <Dialog.ActionTrigger asChild><Button variant="outline">Cancel</Button></Dialog.ActionTrigger>
          <Button colorPalette="teal">Save profile</Button>
        </Dialog.Footer>
      </Dialog.Content>
    </Dialog.Positioner>
  </Portal>
</Dialog.Root>
```

Import all used Chakra components. Test opening, tabbing through controls, Escape behavior, cancel, and focus restoration. Connect Save to validation and persistence in a real app.

## Key takeaways

- Dialogs focus attention on a compact task; drawers provide a sliding panel with more room.
- Give every overlay a title, a clear purpose, and a close path.
- Preserve focus management and keyboard dismissal.
- Explain destructive outcomes and offer a safe cancellation.
- Test long content and controls at narrow viewport widths.
