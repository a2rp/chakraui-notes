# Chapter 033 - Manage Portals, Positioning, and Overlay Layers

## What you will learn

Menus, dialogs, popovers, and tooltips must appear above other page content. A portal can render an overlay in a different part of the DOM so it is not clipped by a parent's overflow or stacking context. Positioning determines where the overlay appears, and layer values determine which overlay sits above another.

## 1. What is a portal?

A portal renders a component outside its usual DOM parent while keeping it in the same React tree. Chakra's `Portal` is commonly used for overlays:

```tsx
import { Dialog, Portal } from "@chakra-ui/react";

function ExampleDialog() {
  return (
    <Dialog.Root>
      <Portal>
        <Dialog.Backdrop />
        <Dialog.Positioner>
          <Dialog.Content>
            <Dialog.Title>Helpful details</Dialog.Title>
            <Dialog.Body>Overlay content appears above the page.</Dialog.Body>
          </Dialog.Content>
        </Dialog.Positioner>
      </Portal>
    </Dialog.Root>
  );
}
```

The dialog remains a child in the React component structure, but the portal can render its DOM near the document root. This helps avoid clipping from a parent with `overflow: hidden`.

## 2. Why stacking contexts matter

A stacking context is a group of elements that the browser layers together. Properties such as positioned elements with a `z-index`, transforms, and opacity can create new contexts. A child with a huge `z-index` may still appear behind an element in a different higher stacking context.

Do not immediately set an enormous `zIndex`. First check whether the element is inside a clipping or stacking context and whether a portal is appropriate.

## 3. Use layer tokens

Chakra UI provides semantic z-index tokens for common interface layers, such as dropdowns, sticky content, modals, and tooltips. Prefer a meaningful token from the system instead of arbitrary values:

```tsx
<Box position="sticky" top="0" zIndex="sticky" bg="white">
  Sticky course navigation
</Box>
```

Overlay components generally manage their own layers. Custom positioned content may need a layer token, but use it consistently with the application's layer scale.

## 4. Position a popover

A popover can choose a placement relative to its trigger:

```tsx
<Popover.Root positioning={{ placement: "bottom-start" }}>
  <Popover.Trigger asChild><Button>More details</Button></Popover.Trigger>
  <Portal>
    <Popover.Positioner>
      <Popover.Content>
        <Popover.Body>Additional course details.</Popover.Body>
      </Popover.Content>
    </Popover.Positioner>
  </Portal>
</Popover.Root>
```

The positioning system can adjust when there is not enough room at the preferred edge. Test near viewport edges and inside scrollable regions.

## 5. Know when to portal

Portals are useful for floating or modal UI that can be clipped or obscured by its surroundings. Not every element needs one. A normal card in the page flow should remain in its ordinary position.

Some components may portal their content by default or provide a `portalled` setting. Follow the component's composition and test in the actual parent layout. Nested overlays such as a menu inside a dialog may require special placement behavior so the child menu is not clipped.

## 6. Handle scrolling and detached triggers

If a floating menu opens inside a scrollable area and its trigger scrolls out of view, the menu should not remain floating in a confusing place. Positioning options can hide an overlay when its trigger becomes detached:

```tsx
<Menu.Root positioning={{ hideWhenDetached: true }}>
  {/* menu trigger and content */}
</Menu.Root>
```

Use the option when it matches the interaction. Verify scrolling with a mouse wheel, keyboard, and touch.

## 7. Keep modal layers coherent

When a dialog is open, its backdrop should cover the page while the dialog content appears above the backdrop. A tooltip or menu launched from within the dialog may need to appear above the dialog content. Use the component's supported portal and layer behavior rather than assigning disconnected z-index numbers to every part.

## 8. Common mistakes

- **A giant z-index value inside the wrong stacking context:** the parent context may still be below another layer.
- **Forgetting a portal for clipped overlay content:** inspect ancestor overflow settings.
- **Portalling ordinary page content:** a portal is for a specific DOM placement need.
- **Overlay remains after trigger scrolls away:** use suitable positioning behavior.
- **Nested overlay appears behind a dialog:** verify portal root and layer ordering.
- **Positioning only tested in the center of a page:** test near viewport edges and inside scroll containers.

## Exercises with answers

### Exercise 1: Explain a portal

Does a portal remove a component from the React tree?

**Answer:** No. It changes where its DOM is rendered while it remains part of the React tree.

### Exercise 2: Fix clipped popup content

A dropdown is cut off by a parent with `overflow: hidden`. What should you inspect?

**Answer:** Whether the dropdown should render through a portal, and whether the parent overflow or positioning context is causing clipping.

### Exercise 3: Choose z-index

Should you set `zIndex="999999"` before checking the layout context?

**Answer:** No. Inspect stacking contexts and use the system's layer tokens or overlay behavior.

### Exercise 4: Scrolling trigger

A menu trigger scrolls out of view while its menu remains open. What positioning behavior can help?

**Answer:** Hide the menu when detached from its trigger, if supported by that component.

### Exercise 5: Portal every element?

Should every card use a portal?

**Answer:** No. Portals are for content that needs a different DOM placement, such as overlays.

## Coding challenge: Repair an overlay inside a card

A tooltip is being clipped by a card that uses `overflow="hidden"`. Render the tooltip content through the appropriate portal composition and position it relative to the trigger. Example:

```tsx
<Tooltip.Root content="This course is currently in progress">
  <Button variant="outline">In progress</Button>
</Tooltip.Root>
```

If your tooltip setup supports a portalled positioner, compose it using the project's Tooltip wrapper and `Portal`. Inspect the tooltip near viewport edges and inside the clipped card. The correct solution depends on the component's configured snippet; retain its trigger and content semantics while ensuring the popup is not constrained by the card's overflow.

## Key takeaways

- Portals change DOM placement without removing a component from the React tree.
- Stacking contexts can explain why a high z-index does not work.
- Use component overlay behavior and meaningful layer tokens.
- Test overlays in scroll containers, near viewport edges, and when nested.
- Avoid arbitrary layer values before diagnosing the actual constraint.
