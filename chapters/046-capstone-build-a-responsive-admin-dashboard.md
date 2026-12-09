# Chapter 046 - Capstone: Build a Responsive Admin Dashboard

## Project goal

Build a simple learning platform dashboard for an administrator. It should show summary statistics, recent learner activity, a responsive navigation area, and a clear action. The example uses local sample data so the layout can be practiced without a server.

## 1. Plan the content

Dashboard sections:

- page header and primary action
- three summary cards
- recent learner activity table
- upcoming reminders

On a narrow screen, show one column. On larger screens, use a wider main area and a smaller sidebar.

## 2. Define sample data

```tsx
type Learner = {
  id: string;
  name: string;
  course: string;
  progress: number;
  status: "In progress" | "Complete";
};

const learners: Learner[] = [
  { id: "l1", name: "Asha Patel", course: "React basics", progress: 72, status: "In progress" },
  { id: "l2", name: "Noah Kim", course: "Accessible forms", progress: 100, status: "Complete" },
  { id: "l3", name: "Mina Roy", course: "Responsive layout", progress: 40, status: "In progress" },
];
```

Stable IDs make reliable list keys. A status should include text rather than color alone.

## 3. Complete dashboard solution

```tsx
import {
  Badge,
  Box,
  Button,
  Flex,
  Grid,
  Heading,
  SimpleGrid,
  Stack,
  Table,
  Text,
} from "@chakra-ui/react";

type Learner = {
  id: string;
  name: string;
  course: string;
  progress: number;
  status: "In progress" | "Complete";
};

const learners: Learner[] = [
  { id: "l1", name: "Asha Patel", course: "React basics", progress: 72, status: "In progress" },
  { id: "l2", name: "Noah Kim", course: "Accessible forms", progress: 100, status: "Complete" },
  { id: "l3", name: "Mina Roy", course: "Responsive layout", progress: 40, status: "In progress" },
];

function StatCard({ label, value, detail }: { label: string; value: string; detail: string }) {
  return (
    <Box p="5" borderWidth="1px" borderRadius="lg" bg="bg.panel">
      <Text color="fg.muted">{label}</Text>
      <Heading mt="2" size="lg">{value}</Heading>
      <Text mt="1" fontSize="sm">{detail}</Text>
    </Box>
  );
}

function ActivityTable() {
  return (
    <Box overflowX="auto" borderWidth="1px" borderRadius="lg">
      <Table.Root minW="36rem" size="sm">
        <Table.Caption>Learner progress overview</Table.Caption>
        <Table.Header>
          <Table.Row>
            <Table.ColumnHeader>Learner</Table.ColumnHeader>
            <Table.ColumnHeader>Course</Table.ColumnHeader>
            <Table.ColumnHeader textAlign="end">Progress</Table.ColumnHeader>
            <Table.ColumnHeader>Status</Table.ColumnHeader>
          </Table.Row>
        </Table.Header>
        <Table.Body>
          {learners.map((learner) => (
            <Table.Row key={learner.id}>
              <Table.Cell>{learner.name}</Table.Cell>
              <Table.Cell>{learner.course}</Table.Cell>
              <Table.Cell textAlign="end">{learner.progress}%</Table.Cell>
              <Table.Cell>
                <Badge colorPalette={learner.status === "Complete" ? "green" : "blue"}>
                  {learner.status}
                </Badge>
              </Table.Cell>
            </Table.Row>
          ))}
        </Table.Body>
      </Table.Root>
    </Box>
  );
}

export default function AdminDashboard() {
  return (
    <Stack as="main" maxW="7xl" mx="auto" p={{ base: "4", md: "8" }} gap="8">
      <Flex
        as="header"
        direction={{ base: "column", md: "row" }}
        align={{ base: "stretch", md: "center" }}
        justify="space-between"
        gap="4"
      >
        <Box>
          <Heading as="h1">Learning dashboard</Heading>
          <Text mt="2" color="fg.muted">Review activity and course progress.</Text>
        </Box>
        <Button colorPalette="teal" alignSelf={{ base: "start", md: "auto" }}>
          Add learner
        </Button>
      </Flex>

      <SimpleGrid columns={{ base: 1, sm: 2, lg: 3 }} gap="4">
        <StatCard label="Active learners" value="128" detail="12 joined this month" />
        <StatCard label="Courses" value="14" detail="3 updated this week" />
        <StatCard label="Completion rate" value="76%" detail="Across active courses" />
      </SimpleGrid>

      <Grid templateColumns={{ base: "1fr", lg: "2fr 1fr" }} gap="6" alignItems="start">
        <Stack gap="4" minW="0">
          <Heading as="h2" size="lg">Recent learner activity</Heading>
          <ActivityTable />
        </Stack>
        <Stack as="aside" gap="4" p="5" borderWidth="1px" borderRadius="lg">
          <Heading as="h2" size="md">Upcoming reminders</Heading>
          <Text>Review the accessible forms course content.</Text>
          <Text>Check in with 5 learners who have not signed in recently.</Text>
          <Button variant="outline" alignSelf="start">View reminders</Button>
        </Stack>
      </Grid>
    </Stack>
  );
}
```

Semantic tokens such as `bg.panel` and `fg.muted` adapt to the configured theme. If your theme does not include a particular token, use a supported semantic token or define it in the system.

## 4. Improve the dashboard

For a real dashboard:

- replace sample data with request-backed data
- add loading, empty, and error states
- make table rows navigable with a clear link or action
- use pagination for long datasets
- add filters that work on mobile
- verify table scrolling and accessible table headers
- connect the Add learner action to a form or page

## Exercises with answers

### Exercise 1: Why use stable learner IDs?

**Answer:** Stable keys help React match rows correctly when learners are added, removed, or reordered.

### Exercise 2: Layout at mobile size

How many columns do the summary cards use at the base breakpoint?

**Answer:** One, from `columns={{ base: 1, sm: 2, lg: 3 }}`.

### Exercise 3: Wide table

Why wrap the table in a horizontal overflow container?

**Answer:** The table can preserve readable columns on a narrow screen without forcing the entire page wider.

### Exercise 4: Status meaning

Why does each badge include a word such as “Complete”?

**Answer:** The text communicates state even if the color cannot be perceived.

### Exercise 5: Real data states

What should appear while the dashboard request is pending?

**Answer:** A loading state, such as skeletons or a status message, instead of an empty table that looks final.

## Coding challenge: Add a course filter

Add a search field above the table that filters learners by name or course. Solution logic:

```tsx
const [query, setQuery] = useState("");
const filtered = learners.filter((learner) =>
  `${learner.name} ${learner.course}`.toLowerCase().includes(query.trim().toLowerCase()),
);
```

Render a labeled `Input`, then map `filtered` in the table. If `filtered.length === 0`, show a helpful empty result message. Test no query, a matching name, a matching course, and a query with no matches.

## Key takeaways

- Organize a dashboard around a small set of useful tasks and information.
- Use responsive grids and keep wide tables usable on small screens.
- Use stable record keys and descriptive status text.
- Replace static examples with explicit loading, error, empty, and success states.
- Keep each dashboard action connected to a real destination or behavior.
