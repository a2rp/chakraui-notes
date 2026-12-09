# Chapter 021 - Use Icons, Avatars, and Badges

## What you will learn

Icons, avatars, and badges add visual cues to interfaces. An icon can represent a familiar action, an avatar can identify a person, and a badge can show a short status or category. This chapter focuses on using them clearly and accessibly.

## 1. Use icons to support a label

An icon is a small visual symbol. It can help a user recognize an action, but an unfamiliar icon should not be the only clue. Install an icon set such as Lucide in the app if you plan to use its examples.

```tsx
import { IconButton } from "@chakra-ui/react";
import { Search } from "lucide-react";

function SearchButton() {
  return (
    <IconButton aria-label="Search lessons" variant="outline">
      <Search />
    </IconButton>
  );
}
```

The button's accessible name explains the action. If the icon is decorative beside visible text, hide it from assistive technology when needed and keep the text label.

```tsx
<Button>
  <Download aria-hidden="true" />
  Download report
</Button>
```

## 2. Use an icon with a visible label

```tsx
import { Button } from "@chakra-ui/react";
import { Plus } from "lucide-react";

function AddCourseButton() {
  return (
    <Button colorPalette="teal">
      <Plus aria-hidden="true" />
      Add course
    </Button>
  );
}
```

Visible text is especially helpful for actions users may not immediately recognize. Keep the icon aligned and sized consistently with the label.

## 3. Build an avatar

Chakra UI v3 uses compound avatar parts:

```tsx
import { Avatar } from "@chakra-ui/react";

function LearnerAvatar() {
  return (
    <Avatar.Root>
      <Avatar.Fallback name="Asha Patel" />
    </Avatar.Root>
  );
}
```

The fallback can display initials when no image is available. When an image is available, use the image part:

```tsx
<Avatar.Root>
  <Avatar.Fallback name="Asha Patel" />
  <Avatar.Image src="/images/asha.jpg" alt="" />
</Avatar.Root>
```

If the image is only a decorative representation and the adjacent text already names the person, an empty alt avoids repeating the name. If the image itself carries information, use an appropriate alternative text. Test the actual fallback behavior and image loading.

## 4. Group avatars

```tsx
import { Avatar, HStack } from "@chakra-ui/react";

function StudyGroup() {
  return (
    <HStack gap="-2" aria-label="Study group members">
      <Avatar.Root size="sm"><Avatar.Fallback name="Asha Patel" /></Avatar.Root>
      <Avatar.Root size="sm"><Avatar.Fallback name="Noah Kim" /></Avatar.Root>
      <Avatar.Root size="sm"><Avatar.Fallback name="Mina Roy" /></Avatar.Root>
    </HStack>
  );
}
```

Overlapping avatars can make it harder to see each person. Use an accessible group label or nearby text when group membership matters. Avoid relying on initials alone if users need to identify a person.

## 5. Display a badge

A badge is a short label that describes a status or category:

```tsx
import { Badge } from "@chakra-ui/react";

function LessonStatus() {
  return <Badge colorPalette="green">Complete</Badge>;
}
```

Examples include `New`, `Draft`, `Complete`, and `In progress`. Keep the label short and meaningful. Do not use a badge color by itself to communicate status.

## 6. Put a badge near its subject

```tsx
import { Badge, Flex, Heading } from "@chakra-ui/react";

function CourseHeading() {
  return (
    <Flex align="center" gap="3" wrap="wrap">
      <Heading size="md">Responsive layout</Heading>
      <Badge colorPalette="purple">New</Badge>
    </Flex>
  );
}
```

The badge is close to the course title it describes. Wrapping prevents the row from becoming wider than a small screen.

## 7. Use status labels consistently

```tsx
const statusPalette = {
  complete: "green",
  progress: "blue",
  planned: "gray",
} as const;

function StatusBadge({ status }: { status: keyof typeof statusPalette }) {
  const label = {
    complete: "Complete",
    progress: "In progress",
    planned: "Planned",
  }[status];

  return <Badge colorPalette={statusPalette[status]}>{label}</Badge>;
}
```

Keep the mapping explicit. If the status list grows, use a typed data object for the label and palette together. The text remains understandable even if the colors are not perceived.

## 8. Common mistakes

- **Icon-only action without a name:** add an `aria-label` to the button.
- **Using an icon as the only status signal:** include text.
- **Repeating an avatar name twice for assistive technology:** decide whether the image is decorative or informative.
- **Using badges for long explanations:** use a text block for longer content.
- **Using many unrelated badge colors:** define consistent status meanings.
- **Forgetting to install the icon package:** add the dependency before importing its icons.

## Exercises with answers

### Exercise 1: Name an icon button

What should an icon-only search button include?

**Answer:** A descriptive accessible name, such as `aria-label="Search lessons"`.

### Exercise 2: Fallback behavior

What can an avatar fallback show when the image is absent?

**Answer:** A person's initials or another suitable fallback based on the provided name.

### Exercise 3: Pick badge content

Should a badge say “Complete” or contain a full paragraph explaining course progress?

**Answer:** Use a short label such as “Complete.” Put longer explanations in regular text.

### Exercise 4: Decorative icon

A button has visible text “Download report” and a download icon. Should the icon repeat the full accessible label?

**Answer:** No. Mark the icon decorative, for example with `aria-hidden="true"`; the visible button text names the action.

### Exercise 5: Communicate status

Why does a green badge still need the word “Complete”?

**Answer:** Color alone does not communicate the status to everyone. Text gives the meaning directly.

## Coding challenge: Create a learner profile row

Build a row with a fallback avatar, learner name, current course, and a status badge. One solution:

```tsx
import { Avatar, Badge, Flex, Stack, Text } from "@chakra-ui/react";

function LearnerRow() {
  return (
    <Flex align="center" gap="3" p="4" borderWidth="1px" borderRadius="lg">
      <Avatar.Root>
        <Avatar.Fallback name="Asha Patel" />
      </Avatar.Root>
      <Stack gap="0" flex="1" minW="0">
        <Text fontWeight="semibold">Asha Patel</Text>
        <Text color="gray.600">Responsive layout</Text>
      </Stack>
      <Badge colorPalette="green">Complete</Badge>
    </Flex>
  );
}
```

Check that the row wraps or adapts gracefully on a narrow screen, the fallback is meaningful, and the status text is visible.

## Key takeaways

- Icons support actions but need labels when no visible text is present.
- Avatar fallbacks help when an image is missing.
- Badges carry short labels for category or status.
- Keep icon, image, and badge meaning accessible and consistent.
- Use text as well as color to communicate important state.
