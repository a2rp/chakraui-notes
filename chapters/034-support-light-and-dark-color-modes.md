# Chapter 034 - Support Light and Dark Color Modes

## What you will learn

A color mode changes the overall appearance of an interface, commonly between light and dark. A theme-aware component uses semantic colors that adapt to the selected mode instead of hard-coded foreground and background pairs. This chapter explains mode-aware tokens, a provider composition, and a simple toggle.

## 1. Prefer semantic colors

A hard-coded white background and dark text can become unreadable in dark mode. Semantic tokens express a role and can use different values in each mode:

```ts
const config = defineConfig({
  theme: {
    semanticTokens: {
      colors: {
        "surface.page": { value: { _light: "white", _dark: "gray.950" } },
        "surface.card": { value: { _light: "gray.50", _dark: "gray.900" } },
        "text.primary": { value: { _light: "gray.900", _dark: "gray.100" } },
        "text.muted": { value: { _light: "gray.600", _dark: "gray.300" } },
      },
    },
  },
});
```

Use these semantic names in components:

```tsx
<Box bg="surface.card" color="text.primary" p="6" borderRadius="lg">
  <Text color="text.muted">This panel adapts to the active mode.</Text>
</Box>
```

Token names must be defined in the system and available to the project types.

## 2. Connect the theme provider

A common Chakra UI setup uses a color mode provider built with a theme manager such as `next-themes`. Install the dependency and compose it with Chakra's provider:

```tsx
import { ChakraProvider } from "@chakra-ui/react";
import { ThemeProvider } from "next-themes";
import type { PropsWithChildren } from "react";
import { system } from "../../theme";

export function Provider({ children }: PropsWithChildren) {
  return (
    <ChakraProvider value={system}>
      <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
        {children}
      </ThemeProvider>
    </ChakraProvider>
  );
}
```

The class on the document allows mode-specific styles to be selected. The `defaultTheme="system"` choice follows the operating system unless the user chooses a preference. Confirm that your app's provider setup matches its framework and rendering mode.

## 3. Add a mode toggle

```tsx
import { Button } from "@chakra-ui/react";
import { useTheme } from "next-themes";

function ColorModeToggle() {
  const { resolvedTheme, setTheme } = useTheme();
  const nextTheme = resolvedTheme === "dark" ? "light" : "dark";

  return (
    <Button
      variant="outline"
      onClick={() => setTheme(nextTheme)}
      aria-label={`Switch to ${nextTheme} mode`}
    >
      Use {nextTheme} mode
    </Button>
  );
}
```

`resolvedTheme` represents the actual mode when the theme is set to `system`. The button label describes the mode it will switch to. In a server-rendered application, theme values may be unavailable during the server render; use the framework's client-only pattern to avoid a hydration mismatch.

## 4. Use mode conditions for local exceptions

Semantic tokens should handle most surface and text colors. For a small one-off adjustment, Chakra supports mode conditions:

```tsx
<Box bg="gray.50" _dark={{ bg: "gray.900" }} p="5">
  Mode-specific surface
</Box>
```

Do not repeat many mode conditions when a semantic token would express a reusable role better.

## 5. Check every state in both modes

Review more than the page background:

- body and muted text
- cards, borders, and dividers
- buttons in hover, active, disabled, and focus states
- form field background and placeholder text
- alerts and status colors
- dialogs, menus, and popovers
- illustrations and icons

A combination that works in light mode may have poor contrast in dark mode. Keep text readable and focus indicators visible in both.

## 6. Persist user preference

A theme manager can remember a user's chosen mode across visits. Respect the operating-system choice when the user has not selected one. Provide a clear control for switching. Avoid overriding the user's preference whenever a page rerenders.

## 7. Common mistakes

- **Using fixed black and white values everywhere:** use semantic roles for surfaces and text.
- **Testing only the page background:** inspect all component states and overlays.
- **Dark mode changes color but lowers contrast:** check foreground and background pairs.
- **Toggle label is unclear:** label the mode the control will activate.
- **Hydration mismatch in server rendering:** render theme-dependent UI only when the client can resolve the mode.
- **Ignoring system preference:** offer a system-following default where appropriate.

## Exercises with answers

### Exercise 1: Choose a token

A card background should be light in light mode and dark in dark mode. What kind of token is a good fit?

**Answer:** A semantic color token describing the card surface, such as `surface.card`.

### Exercise 2: Understand `resolvedTheme`

Why use the resolved mode in a toggle when the selected preference may be `system`?

**Answer:** The resolved mode tells which appearance is currently active after applying the system preference.

### Exercise 3: Label a toggle

If the current mode is dark, what should the toggle's action label say?

**Answer:** “Switch to light mode,” because that is the action it will perform.

### Exercise 4: Check more than background

Name two components that need checking in both modes besides the page background.

**Answer:** Form fields and dialog overlays are two examples. Also inspect buttons, borders, alerts, and focus indicators.

### Exercise 5: Local override or semantic token

A card style is reused across the app. Should every card duplicate `_dark` props or use a shared semantic token?

**Answer:** Use a semantic token for the repeated card surface role.

## Coding challenge: Create a theme-aware panel and toggle

Define a `surface.card` semantic token for both modes, use it on a card, and add a toggle using `useTheme`. The component solution:

```tsx
function ThemeAwarePanel() {
  return (
    <Box bg="surface.card" color="text.primary" p="6" borderRadius="lg" borderWidth="1px">
      <Heading size="md">Your learning plan</Heading>
      <Text color="text.muted">The text and surface adapt to the selected mode.</Text>
      <ColorModeToggle />
    </Box>
  );
}
```

Render this below the combined provider. Test light, dark, and system preferences. Verify that text, borders, buttons, and the toggle label remain clear in all three cases.

## Key takeaways

- Use semantic tokens to let surfaces, text, and borders adapt to a color mode.
- Combine the styling provider with a theme manager when the app needs a persistent mode choice.
- Make the toggle's accessible label describe the mode it will activate.
- Check every component state in both light and dark appearances.
- Use client-only handling for theme-dependent output in server-rendered apps.
