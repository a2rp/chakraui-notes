# Chapter 029 - Build Menus, Popovers, Tooltips, and Hover Cards

## What you will learn

These components reveal additional content without keeping it permanently on the page. A menu offers actions or navigation choices. A popover shows interactive supporting content. A tooltip gives a brief hint. A hover card previews related information. Pick the pattern that matches the content and make sure it also works with a keyboard and touch.

## 1. Build an action menu

```tsx
import { Button, Menu, Portal } from "@chakra-ui/react";

function CourseMenu() {
  return (
    <Menu.Root>
      <Menu.Trigger asChild>
        <Button variant="outline">Course actions</Button>
      </Menu.Trigger>
      <Portal>
        <Menu.Positioner>
          <Menu.Content>
            <Menu.Item value="rename" onSelect={() => console.log("Rename")}>Rename course</Menu.Item>
            <Menu.Item value="duplicate" onSelect={() => console.log("Duplicate")}>Duplicate course</Menu.Item>
            <Menu.Separator />
            <Menu.Item value="archive" color="red.600" onSelect={() => console.log("Archive")}>
              Archive course
            </Menu.Item>
          </Menu.Content>
        </Menu.Positioner>
      </Portal>
    </Menu.Root>
  );
}
```

Each item needs a unique `value`. Menus support keyboard navigation and selection behavior. Use menu items for actions or navigation choices, not as a general container for arbitrary forms.

## 2. Use menu items for navigation

Use a link element when the choice navigates. Chakra's `asChild` composition can combine menu behavior with a router or anchor link:

```tsx
<Menu.Item value="lessons" asChild>
  <a href="/lessons">View lessons</a>
</Menu.Item>
```

For a client-side router, integrate its link component using the composition pattern and navigation behavior supported by the app's router.

## 3. Use a popover for interactive details

A popover can contain controls or detailed content that the user opens intentionally:

```tsx
import { Button, Popover, Portal, Stack, Text } from "@chakra-ui/react";

function ReminderPopover() {
  return (
    <Popover.Root>
      <Popover.Trigger asChild>
        <Button variant="outline">Reminder settings</Button>
      </Popover.Trigger>
      <Portal>
        <Popover.Positioner>
          <Popover.Content>
            <Popover.Arrow />
            <Stack p="4" gap="3">
              <Popover.Title fontWeight="semibold">Weekly reminder</Popover.Title>
              <Text>Choose when you want to review your course.</Text>
              <Button size="sm" colorPalette="teal">Set reminder</Button>
            </Stack>
            <Popover.CloseTrigger aria-label="Close reminder settings" />
          </Popover.Content>
        </Popover.Positioner>
      </Portal>
    </Popover.Root>
  );
}
```

A popover should have an understandable trigger and a clear way to close. Escape and outside interaction are common expected dismissal behaviors.

## 4. Add a tooltip for a brief hint

```tsx
import { Button, Tooltip } from "@chakra-ui/react";

function SaveTooltip() {
  return (
    <Tooltip.Root content="Save your progress">
      <Button>Save</Button>
    </Tooltip.Root>
  );
}
```

A tooltip is brief, supplementary text. It should not contain the only label for an action, a link, or an essential instruction. The control must still make sense when the tooltip is not visible. Tooltips should be available on hover and keyboard focus.

## 5. Show a hover card preview

```tsx
import { HoverCard, Portal, Stack, Text } from "@chakra-ui/react";

function AuthorPreview() {
  return (
    <HoverCard.Root openDelay={300} closeDelay={150}>
      <HoverCard.Trigger asChild>
        <a href="/learners/asha">Asha Patel</a>
      </HoverCard.Trigger>
      <Portal>
        <HoverCard.Positioner>
          <HoverCard.Content>
            <Stack p="4" gap="2">
              <HoverCard.Arrow />
              <Text fontWeight="bold">Asha Patel</Text>
              <Text>Learning frontend layout and accessible forms.</Text>
            </Stack>
          </HoverCard.Content>
        </HoverCard.Positioner>
      </Portal>
    </HoverCard.Root>
  );
}
```

A hover card is a richer preview connected to a trigger. Make sure the trigger remains a normal link or button so users who do not hover can still navigate or act.

## 6. Know which pattern to choose

- **Menu:** a compact set of related commands or navigation options.
- **Popover:** content the user opens and may interact with.
- **Tooltip:** a brief supplemental hint.
- **Hover card:** a preview of related content, often tied to a link.

Do not use a tooltip to hide a long explanation. Put important information in the page or an interactive popover.

## 7. Keyboard and touch expectations

- Menus should open from their trigger, allow keyboard item navigation, and close after appropriate selection.
- Popovers should have a clear close behavior and sensible focus handling.
- Tooltips should appear on keyboard focus as well as pointer hover.
- Hover cards must not make the linked item unusable on touch screens.

Test with keyboard and touch-sized viewports, not just a mouse.

## 8. Common mistakes

- **Putting essential button names only in a tooltip:** label the button directly.
- **Using hover as the only way to access content:** support keyboard and touch interactions.
- **Using a menu for a form:** a popover or dialog may be more appropriate for interactive fields.
- **Missing unique menu item values:** assign a stable value to each item.
- **Too much content in a tooltip:** use page text or a popover.
- **Opening a card preview that blocks its trigger:** check positioning and delays.

## Exercises with answers

### Exercise 1: Choose a pattern

A short hint explains what a save icon does. Which pattern fits?

**Answer:** A tooltip, while also giving the icon button an accessible name.

### Exercise 2: Choose an action list

A button opens Rename, Duplicate, and Archive commands. Which component is appropriate?

**Answer:** A menu.

### Exercise 3: Choose interactive details

A control opens a small panel with a setting and a save button. Which component fits?

**Answer:** A popover, or a dialog if the task is substantial and needs focused interaction.

### Exercise 4: Touch support

Why should a hover card's linked trigger still work without a mouse?

**Answer:** Touch users do not hover. The link must remain usable by activation, and the preview must not be the only path to its destination.

### Exercise 5: Menu values

Why does each menu item need a distinct value?

**Answer:** The menu uses values to identify items and report which one was selected.

## Coding challenge: Build a course actions menu

Create a menu trigger and three actions, including an archive action. Solution:

```tsx
function ActionsMenu() {
  function selectAction(action: string) {
    console.log(`Selected: ${action}`);
  }

  return (
    <Menu.Root>
      <Menu.Trigger asChild><Button variant="outline">Actions</Button></Menu.Trigger>
      <Portal>
        <Menu.Positioner>
          <Menu.Content>
            <Menu.Item value="edit" onSelect={() => selectAction("edit")}>Edit course</Menu.Item>
            <Menu.Item value="share" onSelect={() => selectAction("share")}>Share course</Menu.Item>
            <Menu.Separator />
            <Menu.Item value="archive" onSelect={() => selectAction("archive")}>Archive course</Menu.Item>
          </Menu.Content>
        </Menu.Positioner>
      </Portal>
    </Menu.Root>
  );
}
```

Import `Menu`, `Button`, and `Portal`. Test opening, keyboard movement, selecting each item, and closing with Escape. In a real application, connect each callback to its actual action.

## Key takeaways

- Use menus for commands, popovers for interactive details, tooltips for short hints, and hover cards for previews.
- Keep essential names and instructions visible outside of transient hover content.
- Ensure the patterns work with keyboard and touch.
- Give menu items unique values and clear labels.
- Choose a dialog for interactions that need more room or sustained focus.
