# Chapter 025 - Validate Forms and Show Helpful Errors

## What you will learn

Form validation checks whether entered information is complete and usable. Helpful validation catches common mistakes, points to the exact field, and explains how to correct it. This chapter builds a small React form with Chakra UI field components and client-side checks.

## 1. Validation should help, not punish

A useful validation message answers three questions:

1. Which field needs attention?
2. What is wrong?
3. What can the person do next?

For example, “Enter an email address in the form name@example.com” is more useful than “Invalid.” Keep the entered value when showing an error so the user does not have to start again.

## 2. Use built-in browser constraints

HTML controls support rules such as `required`, `minLength`, and `type="email"`:

```tsx
<Field.Root required>
  <Field.Label>Email</Field.Label>
  <Input name="email" type="email" required autoComplete="email" />
</Field.Root>
```

These constraints can prevent a form from submitting when an input is empty or malformed. They provide a helpful baseline, but the application should still handle its own business rules and validate important data on the server.

## 3. Write a small validation function

Keep the rule logic separate from the presentation:

```tsx
type Values = { name: string; email: string };
type Errors = Partial<Record<keyof Values, string>>;

function validate(values: Values): Errors {
  const errors: Errors = {};
  if (!values.name.trim()) errors.name = "Enter your name.";
  if (!values.email.trim()) errors.email = "Enter your email address.";
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = "Enter an email such as learner@example.com.";
  }
  return errors;
}
```

This example checks common email shape only. It cannot prove that an address exists or belongs to the user. Real applications may need confirmation by email.

## 4. Show field errors in the interface

```tsx
<Field.Root invalid={Boolean(errors.email)} required>
  <Field.Label>Email address</Field.Label>
  <Input
    name="email"
    type="email"
    value={values.email}
    onChange={(event) => setValues({ ...values, email: event.target.value })}
    aria-invalid={Boolean(errors.email)}
    aria-describedby={errors.email ? "email-error" : undefined}
  />
  {errors.email ? (
    <Field.ErrorText id="email-error">{errors.email}</Field.ErrorText>
  ) : (
    <Field.HelperText>We will use this to send course updates.</Field.HelperText>
  )}
</Field.Root>
```

The invalid state provides visual feedback, while text describes the error. The control remains labeled. Do not rely on a red border alone.

## 5. Validate on submit

A beginner-friendly pattern is to validate when the form is submitted:

```tsx
import { useState } from "react";
import { Button, Field, Input, Stack, Text } from "@chakra-ui/react";

type Values = { name: string; email: string };
type Errors = Partial<Record<keyof Values, string>>;

function validate(values: Values): Errors {
  const errors: Errors = {};
  if (!values.name.trim()) errors.name = "Enter your name.";
  if (!values.email.trim()) errors.email = "Enter your email address.";
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = "Enter an email such as learner@example.com.";
  }
  return errors;
}

export default function SignupForm() {
  const [values, setValues] = useState<Values>({ name: "", email: "" });
  const [errors, setErrors] = useState<Errors>({});
  const [message, setMessage] = useState("");

  function submit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const nextErrors = validate(values);
    setErrors(nextErrors);
    if (Object.keys(nextErrors).length > 0) {
      setMessage("Please correct the fields below.");
      return;
    }
    setMessage("Your details are ready to submit.");
  }

  return (
    <Stack as="form" maxW="md" gap="4" onSubmit={submit} noValidate>
      <Field.Root invalid={Boolean(errors.name)} required>
        <Field.Label>Name</Field.Label>
        <Input
          name="name"
          autoComplete="name"
          value={values.name}
          onChange={(event) => setValues({ ...values, name: event.target.value })}
          aria-invalid={Boolean(errors.name)}
        />
        {errors.name && <Field.ErrorText>{errors.name}</Field.ErrorText>}
      </Field.Root>
      <Field.Root invalid={Boolean(errors.email)} required>
        <Field.Label>Email</Field.Label>
        <Input
          name="email"
          type="email"
          autoComplete="email"
          value={values.email}
          onChange={(event) => setValues({ ...values, email: event.target.value })}
          aria-invalid={Boolean(errors.email)}
        />
        {errors.email && <Field.ErrorText>{errors.email}</Field.ErrorText>}
      </Field.Root>
      <Button type="submit" colorPalette="teal">Continue</Button>
      {message && <Text role="status">{message}</Text>}
    </Stack>
  );
}
```

`noValidate` disables the browser's automatic pop-up validation so this example can show its own messages. The app must then implement all desired client-side rules itself. Remove `noValidate` if you want native validation messages too.

## 6. Validate while typing or after blur

Showing an error before someone has had a chance to type can feel frustrating. A common pattern is to show field errors after submit or after a field has been touched. Keep this behavior predictable and avoid changing the input value unexpectedly.

```tsx
const [submitted, setSubmitted] = useState(false);
const showEmailError = submitted && Boolean(errors.email);
```

You can also clear or update the field's error when its value changes, then validate again on submit. The exact strategy depends on the form's complexity.

## 7. Focus the first invalid field

For long forms, after submission fails, help the user reach the first invalid control. Keep the error text near the control and connect it with `aria-describedby` when needed. Do not focus an error summary without also providing a way to move to each field.

## 8. Common mistakes

- **Showing only “Invalid”:** describe the error and how to fix it.
- **Removing typed values after an error:** preserve the user's input.
- **Checking only in the browser:** validate trusted data on the server too.
- **Checking email with an overly strict pattern:** simple patterns can reject valid addresses; explain that format checking is only basic.
- **Displaying errors before input:** choose a deliberate submit/touched strategy.
- **Using color alone:** keep text feedback and programmatic invalid state.
- **Marking a field required only visually:** use the actual required behavior and communicate it clearly.

## Exercises with answers

### Exercise 1: Improve an error

Replace “Bad input” with a useful message for a missing course title.

**Answer:** “Enter a course title.” The message names the correction.

### Exercise 2: Browser or server?

Should the browser be the only place that checks required account information?

**Answer:** No. Browser validation improves usability, but the server must validate trusted input as well.

### Exercise 3: Preserve input

A user enters a name but leaves email empty. Should the form clear the name when showing the email error?

**Answer:** No. Keep the valid entered name so the user can correct only the missing field.

### Exercise 4: Select an error cue

Is a red outline by itself sufficient?

**Answer:** No. Provide an explanatory text message and mark the field invalid programmatically.

### Exercise 5: Decide when to display

Why might a form wait until submission or blur before showing an error?

**Answer:** It avoids telling a person they made an error before they have had a reasonable chance to enter a value.

## Coding challenge: Validate a course request form

Create fields for learner name and course title. Require both, preserve values, and show field-specific errors after submit. The `SignupForm` above is the complete pattern. To adapt it, change the `Values` type, validation function, labels, and helper text. Confirm that submitting an empty form shows both errors and that correcting the values clears the errors after the next validation.

## Key takeaways

- Validation should identify the field and explain a useful correction.
- Use labels, helper text, invalid state, and visible error text together.
- Choose a deliberate timing strategy for validation feedback.
- Preserve entered values when a form has errors.
- The server must enforce important rules independently of the browser.

