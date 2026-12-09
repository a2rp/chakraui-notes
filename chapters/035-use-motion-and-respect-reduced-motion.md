# Chapter 035 - Use Motion and Respect Reduced Motion

## What you will learn

Motion can show that content changed, explain relationships, and provide feedback. Too much motion can distract or cause discomfort. This chapter adds simple transitions, explains when animation helps, and shows how to respect a reduced-motion preference.

## 1. Use motion to explain a change

A small transition can make a hover state feel responsive:

```tsx
<Button
  transition="background 150ms ease, transform 150ms ease"
  _hover={{ transform: "translateY(-1px)" }}
>
  View lesson
</Button>
```

Keep the effect short and subtle. Do not animate every element when the user moves the pointer across a page.

## 2. Use transitions for state changes

```tsx
<Box
  p="5"
  borderRadius="lg"
  transition="box-shadow 180ms ease, border-color 180ms ease"
  _hover={{ shadow: "md", borderColor: "teal.500" }}
>
  Course card
</Box>
```

The transition gives the shadow and border color a smooth change. Hover styling should not be the only way to show that a component is interactive. Use a real link or button when it is actionable.

## 3. Avoid motion that harms usability

Avoid fast flashing, repeated movement, large parallax effects, and animation that blocks reading. Motion should not delay a user's task. Always provide a way to pause long-running movement such as a carousel or marquee.

## 4. Respect reduced motion

People may set an operating-system preference for reduced motion. Use the CSS media query or the styling system's reduced-motion condition to remove nonessential movement.

```tsx
<Box
  transition="transform 180ms ease"
  _hover={{ transform: "translateY(-2px)" }}
  _motionReduce={{ transition: "none", transform: "none" }}
>
  Reduced-motion aware panel
</Box>
```

For custom CSS, use the media query:

```css
@media (prefers-reduced-motion: reduce) {
  .animated-panel {
    animation: none;
    transition: none;
    scroll-behavior: auto;
  }
}
```

Use the condition supported by the installed Chakra system. Keep essential state changes visible even when motion is disabled, for example through text, color, or a static indicator.

## 5. Animate meaningful entrance only

A short fade can help a newly opened panel appear without a sudden jump. However, component overlays already provide controlled animation presets. Prefer the component's built-in motion behavior when available rather than duplicating it with conflicting animation rules.

## 6. Do not animate layout without care

Animating width, height, or large layout changes can cause reflow and make the page feel unstable. Prefer opacity or transform for decorative transitions, and avoid animating content that users are trying to read.

## 7. Test the reduced-motion mode

Test both normal motion and reduced motion. You can change the operating system setting or use browser emulation. Confirm that the feature still works and that removing motion does not hide a state change or remove feedback.

## Common mistakes

- **Adding motion only because it looks impressive:** connect animation to a meaningful state or interaction.
- **Large movement on hover:** use subtle, short transitions.
- **Ignoring reduced motion:** turn off nonessential animation for users who request it.
- **Flashing or looping movement:** avoid rapid visual changes and offer pause controls for ongoing motion.
- **Relying on movement to communicate state:** include a static cue as well.
- **Animating layout properties without testing:** check performance and reading stability.

## Exercises with answers

### Exercise 1: Is motion useful?

A button changes color on hover with a short transition. Is that a reasonable use of motion?

**Answer:** Yes, if the transition is subtle and the control remains clear without it.

### Exercise 2: Reduced motion

What should happen to a decorative loop when reduced motion is enabled?

**Answer:** It should stop or be replaced with a static state, unless the motion is essential to the task.

### Exercise 3: Communicate without motion

How can a loading state remain clear when animation is disabled?

**Answer:** Show visible text such as “Loading your courses” and a static status indicator.

### Exercise 4: Choose animated properties

Why are small transform or opacity transitions often preferable to animating large layout changes?

**Answer:** They are less likely to cause reflow and visual instability.

### Exercise 5: Ongoing animation

What should a user be able to do with a continuously moving carousel?

**Answer:** Pause or stop the movement, and use the controls without the motion preventing interaction.

## Coding challenge: Add a reduced-motion-aware card

Add a small hover lift and remove it when reduced motion is preferred. Solution:

```tsx
<Box
  as="article"
  p="5"
  borderWidth="1px"
  borderRadius="lg"
  transition="transform 160ms ease, box-shadow 160ms ease"
  _hover={{ transform: "translateY(-2px)", shadow: "md" }}
  _motionReduce={{ transition: "none", transform: "none" }}
>
  <Heading size="md">Practice card</Heading>
  <Text>Motion is an optional enhancement, not the only feedback.</Text>
</Box>
```

Inspect it in normal and reduced-motion settings. Confirm that its content and interactive behavior remain clear in both.

## Key takeaways

- Motion should clarify an interaction or state change.
- Keep transitions short and avoid excessive movement.
- Respect the reduced-motion preference for nonessential animation.
- Preserve static feedback when motion is disabled.
- Test animated components at real interaction speeds and with motion reduction enabled.
