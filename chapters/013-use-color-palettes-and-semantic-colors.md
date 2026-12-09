# Chapter 013 - Use Color Palettes and Semantic Colors

## What you will learn

Color helps organize an interface, show emphasis, and communicate a state. A palette is a set of related shades. Semantic colors describe a purpose such as success, warning, or error. This chapter shows how to use color deliberately and keep meaning clear for everyone.

## 1. Use palette shades

Chakra UI palettes include multiple shades, often represented by a color name and number:

```tsx
import { Box, Stack, Text } from "@chakra-ui/react";

function PaletteSample() {
  return (
    <Stack gap="3">
      <Text color="blue.700">Important text</Text>
      <Box p="4" bg="blue.50" color="blue.900">Soft blue panel</Box>
      <Box p="4" bg="blue.600" color="white">Strong blue action area</Box>
    </Stack>
  );
}
```

Lighter shades often work for backgrounds; darker shades often work for readable text. Always check the actual contrast in the rendered interface, especially for small text.

## 2. Give colors a purpose

Use color to reinforce a message, not decorate every element. For instance, a completed lesson can have a green indicator, but it should also say “Complete.”

```tsx
function StatusMessage({ complete }: { complete: boolean }) {
  return (
    <Text color={complete ? "green.700" : "gray.700"}>
      {complete ? "Complete" : "Not started"}
    </Text>
  );
}
```

The text communicates the state even when color cannot be perceived. Color adds emphasis but is not the only source of information.

## 3. Semantic tokens express meaning

A semantic token refers to a role rather than one fixed color. A theme can define that a success surface uses one color in light mode and a different value in dark mode. Components can use the same semantic name in both contexts.

```tsx
<Box bg="bg.subtle" color="fg.default" borderColor="border.muted">
  Theme-aware content
</Box>
```

Exact semantic token names depend on the configured system. Use tokens available in the project's theme. Chapter 016 and Chapter 017 cover system customization and token definitions. Until then, use documented palette values consistently and avoid inventing token names.

## 4. Use color palettes for actions

Chakra UI components can use `colorPalette` to apply a coordinated palette:

```tsx
import { Button, Stack } from "@chakra-ui/react";

function ActionExamples() {
  return (
    <Stack direction="row" gap="3">
      <Button colorPalette="teal">Continue</Button>
      <Button colorPalette="gray" variant="outline">Save for later</Button>
    </Stack>
  );
}
```

The palette gives related component states coordinated colors. Choose one primary action and use stronger styling for it. Supporting actions can use a quieter variant.

## 5. Text and background contrast

Text must be distinguishable from its background. Avoid light text on a light surface and dark text on a very dark surface. Large bold text can tolerate less contrast than small text, but readable contrast should be the goal for all text.

```tsx
<Box bg="blue.700" color="white" p="5" borderRadius="lg">
  <Text fontWeight="bold">Course complete</Text>
  <Text>All six lessons are finished.</Text>
</Box>
```

Test the exact foreground and background combination. A color name alone does not guarantee that the text is readable in every theme or state.

## 6. Design a status message with redundant cues

```tsx
import { Box, Stack, Text } from "@chakra-ui/react";

function FormStatus({ saved }: { saved: boolean }) {
  return (
    <Box
      role="status"
      p="4"
      borderWidth="1px"
      borderColor={saved ? "green.600" : "orange.600"}
      bg={saved ? "green.50" : "orange.50"}
      borderRadius="md"
    >
      <Stack gap="1">
        <Text fontWeight="bold">{saved ? "Saved" : "Changes not saved"}</Text>
        <Text>{saved ? "Your work is up to date." : "Save before leaving this page."}</Text>
      </Stack>
    </Box>
  );
}
```

The status includes a label and explanation, so users do not need to interpret the border color alone. `role="status"` can announce non-urgent updates to assistive technology. Use appropriate live-region behavior for the context and avoid announcing every tiny change.

## 7. Keep a restrained palette

A practical starting point for a small product might use:

- one primary palette for main actions
- neutral colors for most text and surfaces
- one success color
- one warning color
- one error color

Repeated use of the same meaning helps users learn the interface. Avoid assigning a different color to every card or label without a reason.

## 8. Common color mistakes

- **Using color alone for meaning:** include text, an icon with an accessible label, or another cue.
- **Low-contrast text:** check the rendered pair rather than guessing from names.
- **Too many accent colors:** give repeated roles consistent colors.
- **Decorative color overpowering the content:** reserve strong color for priority and interaction.
- **Assuming a color palette is automatically accessible:** test contrast for text, icons, focus indicators, and controls.
- **Using fixed colors everywhere:** semantic tokens can better support themes and modes.

## Exercises with answers

### Exercise 1: Choose a background shade

For a pale information panel with dark readable text, would a shade such as `blue.50` or `blue.900` usually be the better background?

**Answer:** `blue.50` is the pale shade. Pair it with a sufficiently dark text color such as `blue.900` and verify contrast.

### Exercise 2: Make status clear without color

What should accompany a green success indicator?

**Answer:** A text label such as “Saved” or “Complete,” so the meaning is clear without relying on color perception.

### Exercise 3: Pick the action emphasis

A screen has a main “Continue” action and a secondary “Save for later” action. Which should use the stronger visual treatment?

**Answer:** “Continue” should receive the primary treatment. The secondary action should be quieter, such as an outline or plain style.

### Exercise 4: Fix the status message

Why is “green dot” an insufficient success message?

**Answer:** The dot may be missed or indistinguishable. Add a visible label like “Saved successfully” and, when appropriate, an accessible status announcement.

### Exercise 5: Explain semantic color

What is the difference between a semantic token and a palette shade?

**Answer:** A palette shade identifies a color value such as `blue.700`. A semantic token identifies a role, such as a subtle background or error text, and can map differently in different themes.

## Coding challenge: Create a clear status card

Build a card that receives `state` with values `"success"`, `"warning"`, or `"error"`. Show a matching label, explanation, and palette. One solution:

```tsx
type State = "success" | "warning" | "error";

const messages: Record<State, { title: string; detail: string; color: string }> = {
  success: { title: "Saved", detail: "Your changes are stored.", color: "green" },
  warning: { title: "Review needed", detail: "Check the highlighted fields.", color: "orange" },
  error: { title: "Could not save", detail: "Try again after checking your connection.", color: "red" },
};

function StatusCard({ state }: { state: State }) {
  const message = messages[state];
  return (
    <Box role="status" p="4" borderWidth="1px" borderColor={`${message.color}.600`} bg={`${message.color}.50`} borderRadius="md">
      <Text fontWeight="bold">{message.title}</Text>
      <Text>{message.detail}</Text>
    </Box>
  );
}
```

Import `Box` and `Text` from Chakra UI. The status text carries the meaning, and the color reinforces it. If your project's TypeScript configuration does not accept a dynamically composed token string, use an explicit mapping for border and background values in each state.

## Key takeaways

- Use palette shades consistently and check contrast.
- Choose color based on purpose, such as a primary action or a status.
- Pair colors with text or another cue so color is never the only signal.
- Semantic tokens express roles and can adapt to theme choices.
- Keep the palette restrained so important actions remain noticeable.
