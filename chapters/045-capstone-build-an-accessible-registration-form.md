# Chapter 045 - Capstone: Build an Accessible Registration Form

## Project goal

Build a responsive registration form for a learning platform. The form asks for a name, email, password, and agreement to the learning terms. It validates required values, explains errors, preserves entered data, and shows a result after a successful local validation.

## 1. Plan the interface

The page needs:

- a page heading and short explanation
- labeled name, email, and password fields
- a terms checkbox
- field-specific error messages
- a submit button and status feedback

Use one clear column and limit its width. On a phone, every field and action should remain visible without horizontal scrolling.

## 2. Define values and validation

```tsx
type Values = {
  name: string;
  email: string;
  password: string;
  acceptedTerms: boolean;
};

type Errors = Partial<Record<keyof Values, string>>;

function validate(values: Values): Errors {
  const errors: Errors = {};
  if (!values.name.trim()) errors.name = "Enter your name.";
  if (!values.email.trim()) errors.email = "Enter your email address.";
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = "Enter an email such as learner@example.com.";
  }
  if (values.password.length < 8) errors.password = "Use at least 8 characters.";
  if (!values.acceptedTerms) errors.acceptedTerms = "Accept the learning terms to continue.";
  return errors;
}
```

This browser-side email check only looks for a common shape. It does not verify that the address exists. A real service should validate data on the server and handle password security appropriately.

## 3. Complete form solution

```tsx
import { useState } from "react";
import {
  Button,
  Checkbox,
  Field,
  Heading,
  Input,
  Stack,
  Text,
} from "@chakra-ui/react";

type Values = {
  name: string;
  email: string;
  password: string;
  acceptedTerms: boolean;
};
type Errors = Partial<Record<keyof Values, string>>;

const initialValues: Values = { name: "", email: "", password: "", acceptedTerms: false };

function validate(values: Values): Errors {
  const errors: Errors = {};
  if (!values.name.trim()) errors.name = "Enter your name.";
  if (!values.email.trim()) errors.email = "Enter your email address.";
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = "Enter an email such as learner@example.com.";
  }
  if (values.password.length < 8) errors.password = "Use at least 8 characters.";
  if (!values.acceptedTerms) errors.acceptedTerms = "Accept the learning terms to continue.";
  return errors;
}

export default function RegistrationForm() {
  const [values, setValues] = useState<Values>(initialValues);
  const [errors, setErrors] = useState<Errors>({});
  const [message, setMessage] = useState("");

  function update<K extends keyof Values>(key: K, value: Values[K]) {
    setValues((current) => ({ ...current, [key]: value }));
  }

  function submit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const nextErrors = validate(values);
    setErrors(nextErrors);
    if (Object.keys(nextErrors).length > 0) {
      setMessage("Please correct the fields below.");
      return;
    }
    setMessage(`Registration details are ready for ${values.name.trim()}.`);
  }

  return (
    <Stack
      as="main"
      w="full"
      maxW="md"
      mx="auto"
      p={{ base: "4", md: "8" }}
      gap="6"
    >
      <Stack gap="2">
        <Heading as="h1" size="xl">Create your learner account</Heading>
        <Text color="gray.600">Enter your details to start a learning plan.</Text>
      </Stack>

      <Stack as="form" gap="4" onSubmit={submit} noValidate>
        <Field.Root invalid={Boolean(errors.name)} required>
          <Field.Label>Name</Field.Label>
          <Input
            name="name"
            autoComplete="name"
            value={values.name}
            onChange={(event) => update("name", event.target.value)}
            aria-invalid={Boolean(errors.name)}
          />
          {errors.name && <Field.ErrorText>{errors.name}</Field.ErrorText>}
        </Field.Root>

        <Field.Root invalid={Boolean(errors.email)} required>
          <Field.Label>Email address</Field.Label>
          <Input
            name="email"
            type="email"
            autoComplete="email"
            value={values.email}
            onChange={(event) => update("email", event.target.value)}
            aria-invalid={Boolean(errors.email)}
          />
          {errors.email && <Field.ErrorText>{errors.email}</Field.ErrorText>}
        </Field.Root>

        <Field.Root invalid={Boolean(errors.password)} required>
          <Field.Label>Password</Field.Label>
          <Input
            name="password"
            type="password"
            autoComplete="new-password"
            value={values.password}
            onChange={(event) => update("password", event.target.value)}
            aria-invalid={Boolean(errors.password)}
          />
          <Field.HelperText>Use at least 8 characters.</Field.HelperText>
          {errors.password && <Field.ErrorText>{errors.password}</Field.ErrorText>}
        </Field.Root>

        <Field.Root invalid={Boolean(errors.acceptedTerms)}>
          <Checkbox.Root
            checked={values.acceptedTerms}
            onCheckedChange={(details) => update("acceptedTerms", details.checked === true)}
          >
            <Checkbox.HiddenInput name="acceptedTerms" />
            <Checkbox.Control />
            <Checkbox.Label>I accept the learning terms.</Checkbox.Label>
          </Checkbox.Root>
          {errors.acceptedTerms && <Field.ErrorText>{errors.acceptedTerms}</Field.ErrorText>}
        </Field.Root>

        <Button type="submit" colorPalette="teal">Create account</Button>
        {message && <Text role="status">{message}</Text>}
      </Stack>
    </Stack>
  );
}
```

This example validates locally and does not create a real account. Connect the valid values to a secure server action in a real application. Never store plaintext passwords in browser storage or logs.

## 4. Test the form manually

1. Submit with every field empty. Confirm that each required field has an explanation.
2. Enter a malformed email. Confirm that the email error is specific.
3. Enter a password shorter than eight characters.
4. Enter valid values but leave terms unchecked.
5. Complete all fields and submit.
6. Use only a keyboard to reach and operate every field.
7. Resize to a narrow viewport and check for horizontal overflow.

## Exercises with answers

### Exercise 1: Name validation

Why use `trim()` when checking a name?

**Answer:** It treats a value containing only spaces as empty.

### Exercise 2: Password validation

What does the example require for a password?

**Answer:** At least eight characters. A real service should also use secure password handling and may apply additional policy.

### Exercise 3: Preserve values

Should the name field clear when the email has an error?

**Answer:** No. Preserve all entered values so the learner can fix only what is wrong.

### Exercise 4: Terms acceptance

Why should the error be text rather than only a red checkbox border?

**Answer:** Text clearly explains the required action and does not rely on color perception.

### Exercise 5: Is registration complete?

Does a local success message prove the user account was created on a server?

**Answer:** No. It only shows that local validation passed. A server request is required to create an account.

## Coding challenge: Extend the registration form

Add a confirm-password field. Validate that it matches `password`, show “Passwords do not match” when different, and keep both values if validation fails.

**Solution logic:** Add `confirmPassword: string` to `Values`, add a new labeled password input, and include this rule:

```ts
if (values.confirmPassword !== values.password) {
  errors.confirmPassword = "Passwords do not match.";
}
```

Render `Field.ErrorText` under that input when the error exists. Test matching and mismatching values. Do not send either value to a client-side log.

## Key takeaways

- A complete form needs labels, validation, error text, and an understandable result.
- Keep user values when validation fails.
- Checkboxes should have clear labels and explicit state.
- Client-side checks improve usability but do not create accounts or replace server validation.
- Test keyboard flow and narrow-screen layout before considering the form complete.
