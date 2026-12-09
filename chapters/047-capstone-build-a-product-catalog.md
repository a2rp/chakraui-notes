# Chapter 047 - Capstone: Build a Product Catalog

## Project goal

Build a small responsive catalog for learning resources. Learners can search by title, filter by topic, review a card, and add an item to a local selection. This capstone practices data-driven rendering, form controls, responsive grids, empty states, and button feedback.

## 1. Define the product data

```tsx
type Product = {
  id: string;
  title: string;
  topic: string;
  description: string;
  minutes: number;
};

const products: Product[] = [
  { id: "layout", title: "Layout starter", topic: "Design", description: "Practice stacks, flex layouts, and responsive grids.", minutes: 25 },
  { id: "forms", title: "Form checklist", topic: "Accessibility", description: "Build labeled fields with useful validation.", minutes: 20 },
  { id: "theme", title: "Theme tokens", topic: "Design", description: "Use shared colors, spacing, and semantic roles.", minutes: 30 },
  { id: "testing", title: "Testing guide", topic: "Development", description: "Test interactions using accessible queries.", minutes: 35 },
];
```

The `id` remains stable even if a title or description changes. The topic supports filtering, and minutes provide a useful summary.

## 2. Build a reusable product card

```tsx
function ProductCard({ product, onAdd }: {
  product: Product;
  onAdd: (id: string) => void;
}) {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Stack gap="3">
        <Badge colorPalette="teal" alignSelf="start">{product.topic}</Badge>
        <Heading as="h2" size="md">{product.title}</Heading>
        <Text color="fg.muted">{product.description}</Text>
        <Text fontSize="sm">About {product.minutes} minutes</Text>
        <Button colorPalette="teal" alignSelf="start" onClick={() => onAdd(product.id)}>
          Add to plan
        </Button>
      </Stack>
    </Box>
  );
}
```

The card owns its display structure. The parent owns the selection state and passes an action callback.

## 3. Complete catalog solution

```tsx
import { useMemo, useState } from "react";
import {
  Badge,
  Box,
  Button,
  Field,
  Heading,
  Input,
  NativeSelect,
  SimpleGrid,
  Stack,
  Text,
} from "@chakra-ui/react";

type Product = {
  id: string;
  title: string;
  topic: string;
  description: string;
  minutes: number;
};

const products: Product[] = [
  { id: "layout", title: "Layout starter", topic: "Design", description: "Practice stacks, flex layouts, and responsive grids.", minutes: 25 },
  { id: "forms", title: "Form checklist", topic: "Accessibility", description: "Build labeled fields with useful validation.", minutes: 20 },
  { id: "theme", title: "Theme tokens", topic: "Design", description: "Use shared colors, spacing, and semantic roles.", minutes: 30 },
  { id: "testing", title: "Testing guide", topic: "Development", description: "Test interactions using accessible queries.", minutes: 35 },
];

function ProductCard({ product, onAdd }: { product: Product; onAdd: (id: string) => void }) {
  return (
    <Box as="article" p="5" borderWidth="1px" borderRadius="lg">
      <Stack gap="3">
        <Badge colorPalette="teal" alignSelf="start">{product.topic}</Badge>
        <Heading as="h2" size="md">{product.title}</Heading>
        <Text color="fg.muted">{product.description}</Text>
        <Text fontSize="sm">About {product.minutes} minutes</Text>
        <Button colorPalette="teal" alignSelf="start" onClick={() => onAdd(product.id)}>
          Add to plan
        </Button>
      </Stack>
    </Box>
  );
}

export default function ResourceCatalog() {
  const [query, setQuery] = useState("");
  const [topic, setTopic] = useState("all");
  const [selectedIds, setSelectedIds] = useState<string[]>([]);
  const normalizedQuery = query.trim().toLowerCase();

  const visibleProducts = useMemo(() => products.filter((product) => {
    const matchesText = `${product.title} ${product.description}`.toLowerCase().includes(normalizedQuery);
    const matchesTopic = topic === "all" || product.topic === topic;
    return matchesText && matchesTopic;
  }), [normalizedQuery, topic]);

  function addProduct(id: string) {
    setSelectedIds((current) => current.includes(id) ? current : [...current, id]);
  }

  return (
    <Stack as="main" maxW="6xl" mx="auto" p={{ base: "4", md: "8" }} gap="6">
      <Box>
        <Heading as="h1">Learning resource catalog</Heading>
        <Text mt="2" color="fg.muted">Find a resource and add it to your plan.</Text>
      </Box>

      <SimpleGrid columns={{ base: 1, md: 2 }} gap="4">
        <Field.Root>
          <Field.Label>Search resources</Field.Label>
          <Input value={query} onChange={(event) => setQuery(event.target.value)} placeholder="Search by title or description" />
        </Field.Root>
        <Field.Root>
          <Field.Label>Filter by topic</Field.Label>
          <NativeSelect.Root>
            <NativeSelect.Field value={topic} onChange={(event) => setTopic(event.target.value)}>
              <option value="all">All topics</option>
              <option value="Design">Design</option>
              <option value="Accessibility">Accessibility</option>
              <option value="Development">Development</option>
            </NativeSelect.Field>
            <NativeSelect.Indicator />
          </NativeSelect.Root>
        </Field.Root>
      </SimpleGrid>

      <Text role="status">{selectedIds.length} resource(s) in your plan</Text>

      {visibleProducts.length > 0 ? (
        <SimpleGrid columns={{ base: 1, sm: 2, lg: 3 }} gap="5">
          {visibleProducts.map((product) => (
            <ProductCard key={product.id} product={product} onAdd={addProduct} />
          ))}
        </SimpleGrid>
      ) : (
        <Stack align="start" p="6" borderWidth="1px" borderRadius="lg" gap="3">
          <Heading size="md">No matching resources</Heading>
          <Text>Try a different word or choose another topic.</Text>
          <Button variant="outline" onClick={() => { setQuery(""); setTopic("all"); }}>
            Clear filters
          </Button>
        </Stack>
      )}
    </Stack>
  );
}
```

The filtered list is derived from query and topic state. The add action avoids duplicate IDs. This example does not persist the plan; it demonstrates local interaction state.

## 4. Test the project

- Search for a word from a title.
- Search for a word from a description.
- Filter by each topic.
- Combine a search term and a topic.
- Search for a missing term and clear filters.
- Add an item twice and confirm the count does not duplicate.
- Use the controls with a keyboard and check a narrow layout.

## Exercises with answers

### Exercise 1: Why keep an ID?

Why should a resource have an ID separate from its display title?

**Answer:** Titles can change or duplicate. A stable ID identifies the same resource for React keys and selection state.

### Exercise 2: Derive the filtered list

Should `visibleProducts` be independently stored in state?

**Answer:** No. It can be derived from products, query, and topic. Deriving it avoids duplicate state becoming inconsistent.

### Exercise 3: Prevent duplicates

What does `current.includes(id)` check before adding?

**Answer:** Whether the product is already selected.

### Exercise 4: Empty result

What should the empty state tell the learner?

**Answer:** That no resources match and how to adjust the search or filters.

### Exercise 5: Topic filter

Why should the search and topic conditions both pass before a product is shown?

**Answer:** The interface combines both filters, so an item must match the text and selected topic.

## Coding challenge: Add sorting by duration

Add a sort select with options `shortest` and `longest`, then sort a copied filtered array. Solution:

```tsx
const sortedProducts = [...visibleProducts].sort((a, b) =>
  sortOrder === "shortest" ? a.minutes - b.minutes : b.minutes - a.minutes,
);
```

Add `sortOrder` state and a labeled native select. Render `sortedProducts`. Copy the array before sorting so the original `products` constant is not mutated. Test both directions and ensure filters still apply.

## Key takeaways

- Use stable data IDs and a reusable card component.
- Combine search and category state to derive visible data.
- Keep selection ownership in the parent and avoid duplicate items.
- Provide a helpful empty state and a way to reset filters.
- Test filtering, adding, accessibility, and responsive behavior.
