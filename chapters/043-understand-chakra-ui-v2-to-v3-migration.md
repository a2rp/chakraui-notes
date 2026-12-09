# Chapter 043 - Understand Chakra UI v2 to v3 Migration

## What you will learn

A major version upgrade can change provider setup, styling configuration, component structure, prop names, and helper packages. This chapter gives a safe migration process and maps common version 2 patterns to the version 3 approach used in these notes.

## 1. Plan before editing

Before upgrading:

1. Check the current installed version and create a clean branch or backup.
2. Read the migration notes for the exact installed starting version.
3. Upgrade packages and resolve dependency warnings.
4. Migrate provider and theme configuration.
5. Update component APIs in small groups.
6. Run type checks, tests, and builds after each group.
7. Manually test key forms, menus, dialogs, and responsive layouts.

Do not combine a major package upgrade with a full visual redesign. Smaller changes make regressions easier to isolate.

## 2. Provider and theme system changes

Version 2 projects commonly used `extendTheme` and passed a theme prop to the provider. Version 3 uses a system created from configuration and passes it as `value`:

```tsx
// Version 3 style
const system = createSystem(defaultConfig, customConfig);

function Provider({ children }: PropsWithChildren) {
  return <ChakraProvider value={system}>{children}</ChakraProvider>;
}
```

Token values in a custom system use a `{ value: ... }` shape. Convert theme definitions deliberately and verify that all custom tokens still appear correctly.

## 3. Component patterns became compound

Several components are now assembled from named parts. A flat modal structure becomes a dialog composition:

```tsx
<Dialog.Root>
  <Dialog.Trigger asChild><Button>Open</Button></Dialog.Trigger>
  <Portal>
    <Dialog.Backdrop />
    <Dialog.Positioner>
      <Dialog.Content>
        <Dialog.Header><Dialog.Title>Details</Dialog.Title></Dialog.Header>
        <Dialog.Body>Dialog content</Dialog.Body>
      </Dialog.Content>
    </Dialog.Positioner>
  </Portal>
</Dialog.Root>
```

The explicit parts make structure and behavior visible. Similar compound APIs are used for tabs, menus, accordions, fields, and many form controls.

## 4. Common prop and component changes

Examples of migration areas include:

| Older pattern | Version 3 direction |
| --- | --- |
| `colorScheme="blue"` | `colorPalette="blue"` |
| Stack `spacing` prop | Stack `gap` prop |
| flat modal parts | `Dialog.Root`, `Dialog.Content`, and related parts |
| flat select with options | `NativeSelect.Root` and `NativeSelect.Field` |
| custom theme object | `createSystem` plus `defineConfig` |
| provider `theme` value | provider `value` system |
| older toast hook pattern | shared toaster composition and create call |

This table is a starting point, not a complete migration recipe. Check each component's current API and test behavior after changing it.

## 5. Migrate one component at a time

A safe process:

1. Find one use of an older component.
2. Update its imports and structure.
3. Preserve the same accessible labels and interaction.
4. Run TypeScript and the relevant test.
5. Compare visual output at narrow and wide sizes.
6. Repeat for the next component.

For example, changing a Stack prop from `spacing` to `gap` is small. Converting a modal to a compound Dialog is larger and should be tested for focus, Escape handling, and close behavior.

## 6. Update recipes and tokens

If the old theme customizes colors, fonts, spacing, or component variants, recreate those choices in the system configuration. Confirm that component palette values, semantic tokens, and recipe overrides still resolve. Regenerate project theme types after changing configuration if your setup uses type generation.

## 7. Review behavior, not just compilation

Compilation catches invalid imports and props but not every regression. Manually verify:

- form labels and error states
- button loading and disabled state
- menu keyboard navigation
- dialog focus and dismissal
- color mode contrast
- responsive layout
- custom token values
- toasts and other global feedback

## 8. Common migration mistakes

- **Changing only imports:** compound components also need structural changes.
- **Mixing v2 and v3 examples:** use APIs from one major version consistently.
- **Updating theme tokens but not provider:** pass the newly created system.
- **Assuming a successful build means identical behavior:** test interactions.
- **Running broad automated changes without review:** inspect each changed component.
- **Ignoring custom components and recipes:** search for old prop names in shared wrappers too.

## Exercises with answers

### Exercise 1: Provider value

What should a version 3 provider receive for the styling system?

**Answer:** The created system through its `value` prop.

### Exercise 2: Stack spacing

What is the version 3 Stack prop used for spacing between children?

**Answer:** `gap`.

### Exercise 3: Palette prop

What prop replaces the common older `colorScheme` usage?

**Answer:** `colorPalette`.

### Exercise 4: Modal migration

What is the version 3 compound component family for modal prompts?

**Answer:** `Dialog`, composed from `Dialog.Root`, backdrop, positioner, content, and related parts.

### Exercise 5: Test after compile

Name two behaviors to verify after migrating a dialog.

**Answer:** Focus moves into it and returns appropriately, and it closes correctly with Escape or an explicit close action.

## Coding challenge: Migrate a small panel

Convert this older-style layout concept into version 3 conventions:

```tsx
<Stack spacing={4}>
  <Button colorScheme="blue">Continue</Button>
</Stack>
```

Solution:

```tsx
<Stack gap="4">
  <Button colorPalette="blue">Continue</Button>
</Stack>
```

Then update the provider to use the system `value` and test the button's colors. For a larger component such as Modal or Select, migrate every compound part and verify keyboard behavior rather than changing just the imported name.

## Key takeaways

- Upgrade in small, reviewable steps and keep a rollback point.
- Version 3 uses a system-based theme and provider value.
- Compound components require structural updates, not just import changes.
- Verify styles, tokens, interactions, and accessibility after compilation.
- Search shared wrappers and recipes for older API usage.
