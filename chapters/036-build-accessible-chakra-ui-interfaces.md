# Chapter 036 - Build Accessible Chakra UI Interfaces

## What you will learn

Accessibility means people with different abilities can understand and use an interface. Chakra UI provides accessible component patterns, but the application still needs meaningful labels, correct semantics, readable contrast, keyboard support, and useful feedback. This chapter gives a practical checklist and examples.

## 1. Use semantic HTML

Choose elements for their meaning:

```tsx
<Stack as="main">
  <Box as="header"><Heading as="h1">Course library</Heading></Box>
  <Box as="nav" aria-label="Course navigation">...</Box>
  <Box as="section" aria-labelledby="featured-title">
    <Heading id="featured-title" as="h2">Featured courses</Heading>
  </Box>
</Stack>
```

Semantic landmarks help people navigate. Keep heading levels in order and use only one main page heading in most page layouts.

## 2. Label every form control

```tsx
<Field.Root required>
  <Field.Label>Email address</Field.Label>
  <Input type="email" name="email" autoComplete="email" required />
  <Field.HelperText>Use an address you can access.</Field.HelperText>
</Field.Root>
```

A placeholder is not a replacement for a label. Associate help and error text with the related field. Use native labels or the field component's labeling pattern.

## 3. Support keyboard interaction

Every interactive feature should work without a mouse. Test with Tab, Shift+Tab, Enter, Space, arrow keys where appropriate, and Escape for dismissible overlays.

```tsx
<Button onClick={openDialog}>Edit profile</Button>
```

Use a real button for an action so keyboard behavior is built in. A generic `Box` with an `onClick` handler does not automatically become a keyboard-accessible button.

## 4. Keep focus visible

Keyboard users need to know which control is active. Do not remove focus styling without replacing it:

```tsx
<Button _focusVisible={{ outline: "2px solid", outlineColor: "teal.700", outlineOffset: "2px" }}>
  Continue
</Button>
```

Check focus on light and dark backgrounds. Ensure dialogs move focus inside when opened and restore it when closed.

## 5. Do not rely on color alone

A status should include words or another visible cue:

```tsx
<Badge colorPalette="green">Complete</Badge>
```

Use “Complete,” not just a green dot. Error messages should explain the issue, not only change a field border color.

## 6. Provide accessible names for icons

```tsx
<IconButton aria-label="Search lessons">
  <Search aria-hidden="true" />
</IconButton>
```

Icon-only controls need a text name. If an icon is decorative next to visible text, hide it from assistive technology so it is not announced unnecessarily.

## 7. Respect motion and zoom

Respect reduced-motion preferences. Ensure content remains usable when text is enlarged and the viewport is narrow. Do not lock users into a fixed-width page that requires horizontal scrolling for ordinary reading.

## 8. Announce important updates

Dynamic feedback should be exposed in a way assistive technology can announce. Use status patterns for nonurgent updates and alert patterns for important errors. Avoid announcing every keystroke or tiny progress change.

```tsx
<Text role="status" aria-live="polite">Your draft has been saved.</Text>
```

Use the appropriate semantic role and test its behavior with actual assistive technology when possible.

## 9. Accessibility review checklist

- Can every action be reached and used by keyboard?
- Is the current focus visible?
- Does every field have a visible label?
- Are heading levels and landmarks logical?
- Is color contrast adequate in each color mode?
- Do icons and images have correct text alternatives?
- Are errors and status changes clear and associated with controls?
- Can overlays be opened, used, and closed by keyboard?
- Does the page work at narrow width and increased text size?
- Is motion reduced when the user requests it?

## Common mistakes

- **Clickable generic elements:** use buttons and links.
- **Placeholder-only fields:** provide labels.
- **Hidden focus outline:** keep a visible alternative.
- **Color-only status:** add text or another cue.
- **Icon buttons without names:** add accessible labels.
- **Improper heading order:** reflect the content outline.
- **Assuming library defaults solve every issue:** test the actual application content and flows.

## Exercises with answers

### Exercise 1: Choose a semantic control

A control submits a form. Which element should represent it?

**Answer:** A button with `type="submit"`.

### Exercise 2: Label an icon button

What should a button containing only a magnifying glass have?

**Answer:** An accessible name such as `aria-label="Search lessons"`.

### Exercise 3: Focus visibility

What should you do before removing the default outline?

**Answer:** Provide and test a clear replacement focus indicator.

### Exercise 4: Explain an error

Is a red border enough to tell a user what to correct?

**Answer:** No. Add a text message that describes the problem and correction.

### Exercise 5: Keyboard test

Name three keys or key combinations to test on an interactive page.

**Answer:** Tab, Shift+Tab, and Enter. Also test Space, arrow keys for composite controls, and Escape for overlays.

## Coding challenge: Make a profile form accessible

Create a name field, an email field, a submit button, and a status message. Solution outline:

```tsx
<Stack as="form" gap="4" onSubmit={handleSubmit}>
  <Field.Root required>
    <Field.Label>Name</Field.Label>
    <Input name="name" autoComplete="name" required />
  </Field.Root>
  <Field.Root required invalid={Boolean(emailError)}>
    <Field.Label>Email</Field.Label>
    <Input name="email" type="email" aria-invalid={Boolean(emailError)} required />
    {emailError && <Field.ErrorText>{emailError}</Field.ErrorText>}
  </Field.Root>
  <Button type="submit" colorPalette="teal">Save profile</Button>
  <Text role="status">{message}</Text>
</Stack>
```

Implement `handleSubmit` to prevent default submission, validate both values, and set a useful message. Test the form with keyboard only, inspect visible focus, and confirm every error is textually explained.

## Key takeaways

- Semantics, labels, focus, keyboard support, contrast, and feedback work together.
- Use native interactive components and do not rely on color alone.
- Test the real page, not only isolated components.
- Accessibility is part of every chapter and feature, not a final decoration.
