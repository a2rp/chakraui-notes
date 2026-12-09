# Chapter 022 - Build Text Inputs and Text Areas

## What you will learn

Text inputs and text areas let people enter information. A useful field has a visible label, a clear purpose, sensible help text, and an error message when something needs attention. This chapter builds common fields with Chakra UI and React.

## 1. Build a labeled text input

```tsx
import { Field, Input } from "@chakra-ui/react";

function NameField() {
  return (
    <Field.Root>
      <Field.Label>Full name</Field.Label>
      <Input name="fullName" autoComplete="name" placeholder="For example, Asha Patel" />
    </Field.Root>
  );
}
```

A visible label tells everyone what to enter. Placeholder text is only an example or hint; it should not replace a label because it disappears when the user types.

## 2. Set the input type and autocomplete

Choose an input type that matches the expected value:

```tsx
<Field.Root>
  <Field.Label>Email address</Field.Label>
  <Input type="email" name="email" autoComplete="email" />
</Field.Root>
```

`type="email"` can provide a suitable keyboard on mobile and basic browser validation. `autoComplete` helps the browser offer appropriate saved information. Client-side validation does not replace server-side validation.

Common types include `text`, `email`, `password`, `search`, `tel`, `url`, and `number`. Use `number` only for quantities that are genuinely numeric. A phone number is text because it can contain `+`, spaces, and leading zeroes.

## 3. Use help text

```tsx
<Field.Root>
  <Field.Label>Display name</Field.Label>
  <Input name="displayName" />
  <Field.HelperText>This name appears next to your course notes.</Field.HelperText>
</Field.Root>
```

Help text answers a question before it becomes an error. Keep it short and close to the field it explains.

## 4. Build a text area

Use a text area for content that may require several lines:

```tsx
import { Field, Textarea } from "@chakra-ui/react";

function FeedbackField() {
  return (
    <Field.Root>
      <Field.Label>Feedback</Field.Label>
      <Textarea name="feedback" rows={5} placeholder="What was useful?" />
      <Field.HelperText>Share one or two suggestions.</Field.HelperText>
    </Field.Root>
  );
}
```

A text area is suitable for a comment or description. A single-line input is better for a short name or email address.

## 5. Connect a field to React state

A controlled field displays a value stored in React state:

```tsx
import { useState } from "react";
import { Field, Input, Text } from "@chakra-ui/react";

function SearchField() {
  const [query, setQuery] = useState("");

  return (
    <Field.Root>
      <Field.Label>Search lessons</Field.Label>
      <Input value={query} onChange={(event) => setQuery(event.target.value)} />
      <Text>Searching for: {query || "nothing yet"}</Text>
    </Field.Root>
  );
}
```

The `onChange` handler receives an event. `event.target.value` is the current text. A controlled input is useful when the interface must respond immediately to what the user types.

## 6. Show a field error

```tsx
<Field.Root invalid>
  <Field.Label>Email address</Field.Label>
  <Input type="email" aria-invalid="true" aria-describedby="email-error" />
  <Field.ErrorText id="email-error">Enter a valid email address.</Field.ErrorText>
</Field.Root>
```

Use the field's invalid state and a specific error message. The feedback should explain how to fix the problem, not only say “Invalid.” Connect custom descriptions and errors to the control when you build a custom pattern. Chakra field components help manage common relationships.

## 7. A small profile form

```tsx
import { Button, Field, Input, Stack, Textarea } from "@chakra-ui/react";

function ProfileForm() {
  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    console.log(Object.fromEntries(data.entries()));
  }

  return (
    <Stack as="form" gap="4" onSubmit={handleSubmit} maxW="md">
      <Field.Root required>
        <Field.Label>Name</Field.Label>
        <Input name="name" autoComplete="name" required />
      </Field.Root>
      <Field.Root required>
        <Field.Label>Email</Field.Label>
        <Input name="email" type="email" autoComplete="email" required />
      </Field.Root>
      <Field.Root>
        <Field.Label>About you</Field.Label>
        <Textarea name="about" rows={4} />
      </Field.Root>
      <Button type="submit" colorPalette="teal">Save profile</Button>
    </Stack>
  );
}
```

`FormData` reads named fields when the form is submitted. In a real application, validate and submit data to an appropriate service, and show success or error feedback. Do not log sensitive information in production.

## 8. Common mistakes

- **Using placeholder text as the only label:** always provide a visible label or an appropriate accessible name.
- **Choosing `number` for a phone:** phone numbers are identifiers, not arithmetic values.
- **Showing only a red border:** explain the field error in text.
- **Using a text area for one short value:** choose a normal input when one line is enough.
- **Forgetting `name`:** form serialization relies on named controls.
- **Trusting browser validation alone:** validate important data on the server too.

## Exercises with answers

### Exercise 1: Choose an input type

Which type is suitable for an email address?

**Answer:** `type="email"`.

### Exercise 2: Phone number type

Should a phone number use `number` because it contains digits?

**Answer:** No. Use `tel` or text. Phone numbers can contain symbols and leading zeroes and are not used for arithmetic.

### Exercise 3: Label versus placeholder

Can “Enter your name” as a placeholder replace a visible label?

**Answer:** No. The placeholder disappears while typing. Provide a label and use the placeholder only as an optional example.

### Exercise 4: Pick a text area

Which control is appropriate for a multi-sentence feedback message?

**Answer:** `Textarea`.

### Exercise 5: Read input state

Which event value holds the current text in an input change handler?

**Answer:** `event.target.value`.

## Coding challenge: Create a labeled contact form

Create required name and email fields, an optional message text area, and a submit button. One solution:

```tsx
function ContactForm() {
  function submit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const formData = new FormData(event.currentTarget);
    const contact = Object.fromEntries(formData.entries());
    console.log(contact);
  }

  return (
    <Stack as="form" maxW="md" gap="4" onSubmit={submit}>
      <Field.Root required>
        <Field.Label>Name</Field.Label>
        <Input name="name" autoComplete="name" required />
      </Field.Root>
      <Field.Root required>
        <Field.Label>Email</Field.Label>
        <Input name="email" type="email" autoComplete="email" required />
      </Field.Root>
      <Field.Root>
        <Field.Label>Message</Field.Label>
        <Textarea name="message" rows={5} />
      </Field.Root>
      <Button type="submit" colorPalette="teal">Send message</Button>
    </Stack>
  );
}
```

Import `Stack`, `Field`, `Input`, `Textarea`, and `Button`. Test empty required values and a malformed email in the browser. In a production form, provide an explicit server response and accessible feedback.

## Key takeaways

- Label every field and choose a control that matches the data.
- Use helper text for guidance and explicit error text for problems.
- Controlled inputs connect React state to the current value.
- Form fields need names for form submission.
- Validate important data on the server, even when the browser also checks it.
