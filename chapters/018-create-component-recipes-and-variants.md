# Chapter 018 - Create Component Recipes and Variants

## What you will learn

When the same component style appears in several places, a recipe can describe its base appearance and named variants in the theme system. A variant is a deliberate option such as `subtle`, `outlined`, or `featured`. This chapter creates a recipe, registers it in the system, and uses it in a reusable component.

## 1. Why use a recipe?

Imagine several cards share the same padding and radius, but some are highlighted. Copying style props everywhere makes future changes repetitive. A recipe centralizes the shared base and provides variants for intentional differences.

```text
Recipe
├── base styles used by every version
├── variant: subtle
├── variant: outlined
└── variant: featured
```

Use a recipe when repeated styles belong to the same design pattern. A one-off style may be simpler as component props.

## 2. Define a custom recipe

Create `src/theme/lesson-card.recipe.ts`:

```ts
import { defineRecipe } from "@chakra-ui/react";

export const lessonCardRecipe = defineRecipe({
  base: {
    display: "block",
    padding: "5",
    borderRadius: "lg",
  },
  variants: {
    variant: {
      subtle: {
        background: "bg.subtle",
        borderWidth: "1px",
        borderColor: "border.muted",
      },
      featured: {
        background: "teal.50",
        borderWidth: "1px",
        borderColor: "teal.600",
        boxShadow: "sm",
      },
    },
    density: {
      compact: { padding: "3" },
      comfortable: { padding: "6" },
    },
  },
  defaultVariants: {
    variant: "subtle",
    density: "comfortable",
  },
});
```

`base` styles apply to all variants. The `variant` and `density` properties offer named choices. `defaultVariants` define what happens when a caller does not choose one.

## 3. Register the recipe with the system

Add the recipe to the custom configuration:

```ts
// src/theme.ts
import { createSystem, defaultConfig, defineConfig } from "@chakra-ui/react";
import { lessonCardRecipe } from "./theme/lesson-card.recipe";

const config = defineConfig({
  theme: {
    recipes: {
      lessonCard: lessonCardRecipe,
    },
  },
});

export const system = createSystem(defaultConfig, config);
```

The recipe key `lessonCard` is the name used to look it up. Keep that key consistent with the component that uses it.

## 4. Apply the recipe with `useRecipe`

```tsx
import { Box, Heading, Text, useRecipe } from "@chakra-ui/react";
import { lessonCardRecipe } from "./theme/lesson-card.recipe";

type LessonCardProps = {
  title: string;
  description: string;
  variant?: "subtle" | "featured";
};

function LessonCard({ title, description, variant = "subtle" }: LessonCardProps) {
  const recipe = useRecipe({ recipe: lessonCardRecipe });
  const styles = recipe({ variant, density: "comfortable" });

  return (
    <Box css={styles}>
      <Heading size="md">{title}</Heading>
      <Text mt="2">{description}</Text>
    </Box>
  );
}
```

The hook provides a function that resolves recipe variants into styles. The Box receives those styles through `css`. If your app registers and uses the recipe by its theme key, use the key-based recipe lookup supported by your version and generated types.

## 5. Offer a variant through props

```tsx
<LessonCard
  title="Responsive layout"
  description="Make the page fit a range of screens."
  variant="featured"
/>
```

The caller chooses the variant based on its role. Do not create a new variant for every tiny visual difference. A small meaningful set is easier to understand and maintain.

## 6. Boolean and compound variants

A boolean variant can represent a simple on/off design choice:

```ts
const badgeRecipe = defineRecipe({
  base: { borderRadius: "full", px: "3", py: "1" },
  variants: {
    strong: {
      true: { fontWeight: "bold", boxShadow: "sm" },
      false: { fontWeight: "medium" },
    },
  },
});
```

A compound variant applies styles only when multiple choices are used together:

```ts
const panelRecipe = defineRecipe({
  variants: {
    variant: {
      solid: { borderWidth: "0" },
      outline: { borderWidth: "1px" },
    },
    size: {
      small: { padding: "3" },
      large: { padding: "6" },
    },
  },
  compoundVariants: [
    {
      variant: "outline",
      size: "large",
      css: { borderWidth: "2px" },
    },
  ],
});
```

Compound variants help represent a real design rule. Keep the combinations limited. If many combinations grow hard to follow, split the component or simplify the options.

## 7. Use recipe props safely

A custom component should describe its accepted variant values in TypeScript. You can generate theme types with the project's configured tooling so custom names are recognized.

```tsx
type CardVariant = "subtle" | "featured";

type CardProps = {
  variant?: CardVariant;
  children: React.ReactNode;
};
```

If recipe config changes and types appear stale, regenerate them with the theme type-generation command configured in your project. Then run the TypeScript check.

## 8. Recipes and slot recipes

A regular recipe styles one component root. A slot recipe styles multiple named parts of a compound component, such as a root, label, and control. Use a regular recipe for a single visual block. Slot recipes are useful when one pattern has several coordinated parts. They are covered later with complex component compositions.

## 9. Common mistakes

- **Registering a recipe under one key and looking up another:** keep names aligned.
- **Defining variants but not using them:** pass the variant values to the recipe function.
- **Creating too many variants:** keep names tied to clear design meaning.
- **Duplicating styles outside the recipe:** centralize styles that are truly shared.
- **Forgetting default variants:** decide how the component should look if callers omit a choice.
- **Ignoring type generation:** custom recipe options may need generated types.

## Exercises with answers

### Exercise 1: Identify base styles

Do base styles apply to one variant or all variants?

**Answer:** Base styles apply to every variant.

### Exercise 2: Pick a recipe use case

A card pattern appears in eight places with the same border and padding. Is a recipe useful?

**Answer:** Yes. A recipe can keep the common style and any meaningful variants consistent.

### Exercise 3: Fix the variant name

A recipe defines `variant: { subtle: ..., featured: ... }`. Is `variant="bright"` valid?

**Answer:** No. Use one of the defined values, `subtle` or `featured`, or add `bright` intentionally to the recipe and types.

### Exercise 4: Choose regular or slot recipe

A button has one styled root. Which recipe type is a reasonable fit?

**Answer:** A regular recipe. A slot recipe is for multiple named coordinated parts.

### Exercise 5: Why default variants?

What happens if a caller omits a variant and a default is defined?

**Answer:** The recipe uses the default variant, providing predictable styling.

## Coding challenge: Build a reusable status card

Create a `StatusCard` with `info` and `success` variants and a default variant. The complete recipe and component pattern:

```ts
import { defineRecipe } from "@chakra-ui/react";

export const statusCardRecipe = defineRecipe({
  base: { padding: "4", borderRadius: "md", borderWidth: "1px" },
  variants: {
    status: {
      info: { bg: "blue.50", borderColor: "blue.600" },
      success: { bg: "green.50", borderColor: "green.600" },
    },
  },
  defaultVariants: { status: "info" },
});
```

```tsx
import { Box, Text, useRecipe } from "@chakra-ui/react";
import { statusCardRecipe } from "./status-card.recipe";

type Status = "info" | "success";

function StatusCard({ status = "info", children }: { status?: Status; children: React.ReactNode }) {
  const recipe = useRecipe({ recipe: statusCardRecipe });
  return <Box css={recipe({ status })}><Text>{children}</Text></Box>;
}
```

Try both variants. Confirm that the text explains the status and the background is not the only indication.

## Key takeaways

- A recipe centralizes base styles and meaningful variants.
- Register recipes in the system and use the same key consistently.
- Use a regular recipe for one root and a slot recipe for multiple coordinated parts.
- Keep variants understandable, limited, and typed.
- Regenerate theme types when the project configuration changes.
