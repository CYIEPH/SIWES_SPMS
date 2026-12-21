
# Week 2 – Day 4: CSS Layouts and Responsive Design

## 1. Introduction

CSS layouts determine how HTML elements are arranged
within a web page.

Responsive web design ensures that a website adapts
to different screen sizes, including:

- Desktop computers
- Laptop computers
- Tablets
- Smartphones

A responsive website should remain readable and usable
without unnecessary horizontal scrolling.

## 2. Normal Document Flow

Normal document flow is the default arrangement of
HTML elements before special layout rules are applied.

Block elements normally appear vertically, while inline
elements flow horizontally within lines of text.

Understanding normal flow is important before learning
more advanced CSS layout techniques.

## 3. The Display Property

The display property controls how an element generates
boxes and participates in a layout.

Common values include:

- block
- inline
- inline-block
- none
- flex
- grid

### Block Elements

Block elements normally start on a new line and occupy
the available width of their containing block.

Examples:

- div
- p
- section
- header
- footer

CSS example:

```css
section {
    display: block;
}
```

### Inline Elements

Inline elements normally flow within a line of text.

Examples:

- span
- a
- strong
- em

CSS example:

```css
span {
    display: inline;
}
```

Width and height do not normally apply to ordinary
non-replaced inline elements.

### Inline-block Elements

Inline-block elements flow alongside other inline
elements but support width and height.

```css
button {
    display: inline-block;
    padding: 10px;
}
```

### Display None

The value none removes an element from the layout.

```css
.hidden {
    display: none;
}
```

Unlike visibility: hidden, display: none does not
preserve the element's layout space.

## 4. CSS Flexbox

Flexbox stands for Flexible Box Layout.

It is a one-dimensional layout system used to arrange
elements along a main axis.

Example:

```css
.container {
    display: flex;
    gap: 15px;
}
```

The container becomes a flex container.

Its direct children become flex items.

### Flex Container Properties

- display: flex
- flex-direction
- justify-content
- align-items
- flex-wrap
- gap

### Flex Direction

The flex-direction property determines the main axis.

Possible values:

- row
- row-reverse
- column
- column-reverse

Example:

```css
.container {
    display: flex;
    flex-direction: row;
}
```

### Justify Content

Controls the distribution of items along the main axis.

Common values:

- flex-start
- flex-end
- center
- space-between
- space-around
- space-evenly

### Align Items

Controls the alignment of items along the cross axis.

Common values:

- stretch
- flex-start
- flex-end
- center
- baseline

### Flex Wrap

Allows flex items to move onto additional lines
when the available space is insufficient.

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

### Flex Item Properties

- flex-grow
- flex-shrink
- flex-basis
- flex
- align-self

Example:

```css
.item {
    flex: 1;
}
```

Flexbox is commonly used for:

- Navigation bars
- Button groups
- Toolbars
- Horizontal or vertical alignment
- Flexible card arrangements

## 5. CSS Grid

CSS Grid is a two-dimensional layout system.

It allows developers to control rows and columns
within the same layout.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

The fr unit represents a fraction of the available
space in a grid container.

The example creates three equally sized flexible columns.

### Common Grid Properties

- display: grid
- grid-template-columns
- grid-template-rows
- gap
- grid-column
- grid-row

### The Repeat Function

The repeat() function simplifies repeated track sizes.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

### The Minmax Function

The minmax() function defines minimum and maximum
sizes for a grid track.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
}
```

CSS Grid is commonly used for:

- Dashboard layouts
- Card collections
- Image galleries
- Multi-column page structures
- Form layouts

## 6. Flexbox Versus CSS Grid

| Feature | Flexbox | CSS Grid |
|---------|---------|----------|
| Dimensions | One-dimensional | Two-dimensional |
| Primary arrangement | Row or column | Rows and columns |
| Navigation | Suitable | Possible |
| Dashboard layout | Possible | Suitable |
| Card collections | Suitable | Suitable |

Both layout systems can be used together.

## 7. CSS Positioning

The position property controls how elements are
positioned within a document.

### Static

The default positioning behaviour.

```css
.element {
    position: static;
}
```

### Relative

The element remains in normal flow but can be
visually offset from its original position.

```css
.element {
    position: relative;
    top: 10px;
}
```

### Absolute

The element is removed from normal flow and positioned
relative to its containing block, commonly established
by its nearest positioned ancestor.

```css
.parent {
    position: relative;
}

.child {
    position: absolute;
    top: 10px;
    right: 10px;
}
```

### Fixed

The element is normally positioned relative to the
viewport and remains visible while scrolling.

```css
.element {
    position: fixed;
    bottom: 20px;
    right: 20px;
}
```

### Sticky

The element behaves like a relatively positioned
element until it reaches a specified scrolling threshold.

```css
.element {
    position: sticky;
    top: 0;
}
```

Sticky positioning is constrained by its scrolling
container and containing block.

## 8. The Viewport

The viewport is the visible area of a web page
within a browser.

The viewport meta element helps mobile browsers
display responsive web pages correctly.

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

This element should be included in responsive
HTML documents.

## 9. Media Queries

Media queries apply CSS rules when specified
conditions are satisfied.

Example:

```css
@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

The enclosed CSS rules apply when the viewport
is at least 768 CSS pixels wide.

## 10. Breakpoints

Breakpoints are viewport widths at which a layout
changes to accommodate available space.

For this practical, we will use:

- Below 768px: Mobile layout
- 768px and above: Tablet-sized layout
- 1024px and above: Desktop-sized layout

These are practical design choices, not universal
device classifications.

Breakpoints should ultimately be determined by
the needs of the content.

## 11. Mobile-first Design

Mobile-first design begins with styles suitable
for smaller screens.

Additional styles are introduced for larger screens
using min-width media queries.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr;
}

@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1024px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

## 12. Responsive Images

Images should not overflow their containers.

```css
img {
    max-width: 100%;
    height: auto;
}
```

This allows an image to shrink when necessary
while preserving its aspect ratio.

## 13. Responsive Forms

Responsive forms should:

- Fit within the available screen width.
- Provide readable labels.
- Have appropriately sized input controls.
- Avoid unnecessary horizontal scrolling.
- Provide visible keyboard focus indicators.
- Use sufficient spacing between controls.

## 14. Testing Responsive Websites

Browser Developer Tools provide device emulation
for testing different viewport sizes.

Testing should include:

- Small mobile screens
- Large mobile screens
- Tablets
- Laptop screens
- Desktop screens

Device emulation is useful but does not completely
replace testing on real devices.

## 15. Practical Exercises

Create the following files:

1. layout-practice.html
2. layout.css
3. responsive.css

Demonstrate:

- Block, inline and inline-block elements.
- Flexbox navigation.
- CSS Grid card layouts.
- Relative and absolute positioning.
- Mobile-first media queries.
- Responsive student registration and login forms.

## 16. Expected Learning Outcomes

Students should be able to:

1. Explain normal document flow.
2. Distinguish common display values.
3. Create flexible layouts using Flexbox.
4. Create multi-column layouts using CSS Grid.
5. Explain the different positioning values.
6. Write and apply media queries.
7. Develop responsive web interfaces.
8. Test layouts using browser Developer Tools.

## 17. Development Scope

This practical focuses on frontend layout and
responsive design.

JavaScript interactions, PHP processing, authentication
and database operations remain outside today's scope.
