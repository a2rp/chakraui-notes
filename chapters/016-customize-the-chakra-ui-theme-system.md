# Chapter 016 - Customize the Chakra UI Theme System

## What you will learn

A theme system gives an application consistent design choices. With Chakra UI version 3, you configure a system, create it from a base configuration plus your custom settings, and pass it to the provider. This chapter explains the pieces and builds a small theme that adds a brand color and global styles.

## 1. What the system contains

The system controls shared styling behavior. It can define design tokens, breakpoints, semantic colors, recipes, and global CSS. Rather than choosing unrelated values in every component, a team can define a shared vocabulary and use it across the application.

A common customization flow is:

```text
configuration object
       ↓
createSystem(base config, custom config)
       ↓
ChakraProvider value={system}
       ↓
components use the shared styles and tokens
```

Start from the default configuration when you want to adjust a few things. Starting from a minimal base configuration removes built-in values and is an advanced choice.

## 2. Create a custom system

Create `src/theme.ts`:

```ts
import { createSystem, defaultConfig, defineConfig } from "@chakra-ui/react";

const customConfig = defineConfig({
  theme: {
    tokens: {
      colors: {
        brand: {
          500: { value: "#176B5B" },
          600: { value: "#105447" },
        },
      },
    },
  },
});

export const system = createSystem(defaultConfig, customConfig);
```

Each token value is wrapped in an object with a `value` field. This format lets the system process the token and generate the corresponding styles.

Use the custom system in the provider:

```tsx
// src/components/ui/provider.tsx
import { ChakraProvider } from "@chakra-ui/react";
import type { PropsWithChildren } from "react";
import { system } from "../../theme";

export function Provider({ children }: PropsWithChildren) {
  return <ChakraProvider value={system}>{children}</ChakraProvider>;
}
```

Adjust the relative import path to match your actual folder layout. Do not leave `defaultSystem` in the provider if you intend to use the custom `system`.

## 3. Use the custom token

The added palette can be used in style props and component palettes:

```tsx
import { Button, Stack, Text } from "@chakra-ui/react";

function BrandPanel() {
  return (
    <Stack gap="3">
      <Text color="brand.600">A heading in the brand palette</Text>
      <Button colorPalette="brand">Continue</Button>
    </Stack>
  );
}
```

For a component palette to have every state shade it needs, define an appropriate range of shades and test the component in all variants and states. Two shades are enough to illustrate token access, but a production palette generally needs more coordinated values.

## 4. Add global CSS with a reason

Global styles apply broadly to the document. Use them for true application-wide rules, not for styles that belong to one component.

```ts
const customConfig = defineConfig({
  globalCss: {
    "html, body": {
      minHeight: "100%",
    },
    body: {
      margin: 0,
    },
  },
});
```

You can include `globalCss` alongside `theme` in the same configuration object. Avoid broad rules that unexpectedly override component styles. A global rule should be simple, intentional, and tested with the whole app.

## 5. Configure a semantic color token

A palette describes shades. A semantic token describes meaning, such as a surface or text role:

```ts
const customConfig = defineConfig({
  theme: {
    semanticTokens: {
      colors: {
        "surface.canvas": {
          value: { _light: "white", _dark: "gray.900" },
        },
        "text.primary": {
          value: { _light: "gray.900", _dark: "gray.100" },
        },
      },
    },
  },
});
```

The exact token organization should follow the project's conventions. A semantic token lets components ask for a role rather than choosing a separate fixed color for each mode.

```tsx
<Box bg="surface.canvas" color="text.primary" p="6">
  Theme-aware content
</Box>
```

Make sure the token is valid for the current system and generated TypeScript types in the project.

## 6. Understand base config and default config

- `defaultConfig` contains the normal built-in styling configuration and is a useful base for extending the system.
- `defaultBaseConfig` contains foundational configuration without the regular built-in token and recipe set. Use it only when intentionally building more from scratch.
- `defineConfig` helps describe configuration with type support.
- `createSystem` creates the system used by the provider.

Most beginners should begin with `defaultConfig`, then add only the custom settings they need.

## 7. Keep configuration organized

As the theme grows, divide responsibilities into clear files:

```text
src/
├── components/
│   └── ui/
│       └── provider.tsx
└── theme/
    ├── index.ts
    ├── tokens.ts
    └── recipes.ts
```

This structure is optional. A small project may keep everything in `theme.ts`. Split files when it makes changes easier to understand, not just to create more files.

## 8. Verify theme changes

After changing a system:

1. Restart the development server if the configuration is not picked up.
2. Confirm the provider imports the custom system.
3. Render a component that uses a newly defined token.
4. Run the TypeScript check or production build.
5. Inspect light and dark appearances if semantic values are defined.
6. Check components in disabled, hover, focus, and active states.

If a token name is underlined by TypeScript, generate or update the project's theme typings using the project's configured type-generation command. Follow the package scripts in that project rather than guessing a script name.

## 9. Common mistakes

- **Defining a theme but not using it:** pass the created system through the provider's `value` prop.
- **Using version 2 theme APIs:** this course uses the system-based version 3 configuration.
- **Forgetting `{ value: ... }`:** token definitions need the expected value object.
- **Inventing a token name:** define it in the config and ensure types are updated.
- **Starting from scratch accidentally:** choose the default config if you want built-in components and tokens.
- **Adding broad global styles:** limit global rules to intentional document-wide behavior.
- **Defining too few palette shades:** test every state and variant that relies on the palette.

## Exercises with answers

### Exercise 1: Name the configuration steps

What function creates the styling system from a base config and custom config?

**Answer:** `createSystem`.

### Exercise 2: Fix the token structure

Why is this token definition incomplete?

```ts
colors: { brand: { 500: "#176B5B" } }
```

**Answer:** The token value should be wrapped in an object: `500: { value: "#176B5B" }`.

### Exercise 3: Connect the system

Where does the custom system go when rendering the app?

**Answer:** Pass it as the `value` prop to `ChakraProvider`, such as `<ChakraProvider value={system}>`.

### Exercise 4: Choose a base configuration

You want to keep built-in tokens and only add a brand palette. Which is the sensible base for a beginner?

**Answer:** `defaultConfig`.

### Exercise 5: Palette or semantic token

You want components to request the page canvas color, which can vary by color mode. Which type is the better fit?

**Answer:** A semantic color token, because it describes the role and can map differently in each mode.

## Coding challenge: Add a brand palette and use it

Define a custom brand shade, create the system, pass it to the provider, and render text using it. Complete theme and provider solution:

```ts
// src/theme.ts
import { createSystem, defaultConfig, defineConfig } from "@chakra-ui/react";

const config = defineConfig({
  theme: {
    tokens: {
      colors: {
        brand: {
          500: { value: "#176B5B" },
          600: { value: "#105447" },
        },
      },
    },
  },
});

export const system = createSystem(defaultConfig, config);
```

```tsx
// src/components/ui/provider.tsx
import { ChakraProvider } from "@chakra-ui/react";
import type { PropsWithChildren } from "react";
import { system } from "../../theme";

export function Provider({ children }: PropsWithChildren) {
  return <ChakraProvider value={system}>{children}</ChakraProvider>;
}
```

```tsx
// In a component below Provider
<Text color="brand.600">Welcome to the course</Text>
```

Run the app and build. If the custom token type is not yet recognized, update the generated theme types using the configured tooling and verify the spelling.

## Key takeaways

- Chakra UI v3 customization uses a created system passed through the provider.
- Extend `defaultConfig` for small customizations while retaining standard defaults.
- Define token values using the expected value object.
- Semantic tokens describe roles and can support different color modes.
- Verify the rendered result and TypeScript types after customizing configuration.
