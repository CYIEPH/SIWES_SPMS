
# Week 2 – Day 3: CSS Fundamentals and Styling

## 1. Introduction to CSS

CSS stands for Cascading Style Sheets.

It is a stylesheet language used to describe how HTML
elements should be presented in a web browser.

HTML defines the structure and meaning of a web page.
CSS controls its visual presentation.

For example:

HTML:
```html
<h1>Student Profile Management System</h1>
```

CSS:
```css
h1 {
    color: navy;
    font-size: 30px;
}
```

The HTML creates the heading, while CSS changes its
colour and size.

## 2. How CSS Works

A browser combines HTML and CSS when displaying a page.

The browser:

1. Reads the HTML document.
2. Builds the Document Object Model (DOM).
3. Reads the CSS rules.
4. Determines which rules apply to each element.
5. Calculates styles and displays the page.

CSS does not replace HTML. Both technologies work together.

## 3. Three Ways to Apply CSS

### A. Inline CSS

Inline CSS is written directly inside an HTML element
using the style attribute.

Example:

```html
<h1 style="color: blue;">Welcome</h1>
```

Advantages:
- Quick for small experiments.
- Applies directly to one element.

Disadvantages:
- Difficult to maintain across many elements.
- Mixes presentation with HTML structure.
- Not suitable for larger projects.

### B. Internal CSS

Internal CSS is written inside a style element
within the HTML document's head section.

Example:

```html
<head>
    <style>
        h1 {
            color: blue;
        }
    </style>
</head>
```

Advantages:
- Keeps CSS separate from individual HTML elements.
- Useful for styling a single page.

Disadvantages:
- The same styles may need to be repeated
  in several HTML documents.

### C. External CSS

External CSS is written in a separate .css file
and connected to HTML using the link element.

Example:

```html
<link rel="stylesheet" href="style.css">
```

The stylesheet:

```css
h1 {
    color: blue;
}
```

Advantages:
- Separates structure from presentation.
- Allows several pages to share one stylesheet.
- Easier to maintain and update.
- Encourages reusable code.

External CSS is the preferred approach for this project.

## 4. CSS Syntax

A CSS rule normally contains a selector and a declaration
block.

Example:

```css
p {
    color: black;
    font-size: 16px;
}
```

Explanation:

- p is the selector.
- color and font-size are properties.
- black and 16px are values.
- Each property-value pair is a declaration.
- Curly braces contain the declarations.
- A semicolon ends each declaration.

General structure:

```css
selector {
    property: value;
}
```

## 5. CSS Selectors

Selectors identify the HTML elements to which
CSS declarations should apply.

### Element Selector

Selects all elements with a particular HTML tag.

```css
p {
    color: gray;
}
```

This selects every paragraph.

### Class Selector

Selects elements with a particular class attribute.

HTML:

```html
<p class="notice">Important information</p>
```

CSS:

```css
.notice {
    color: darkred;
}
```

A class can be used by multiple HTML elements.

### ID Selector

Selects an element with a particular id attribute.

HTML:

```html
<h1 id="page-title">Welcome</h1>
```

CSS:

```css
#page-title {
    color: navy;
}
```

An ID should identify a unique element within a page.

### Universal Selector

Selects all elements.

```css
* {
    box-sizing: border-box;
}
```

### Grouping Selector

Applies the same declarations to several selectors.

```css
h1, h2, h3 {
    color: navy;
}
```

### Descendant Selector

Selects elements located inside another element.

```css
nav a {
    text-decoration: none;
}
```

This selects links inside navigation elements.

### Attribute Selector

Selects elements based on an attribute or its value.

```css
input[type="email"] {
    border-color: blue;
}
```

## 6. Colours and Backgrounds

CSS supports several ways of specifying colours.

### Colour Names

```css
h1 {
    color: blue;
}
```

### Hexadecimal Colours

```css
body {
    background-color: #f4f6f9;
}
```

### RGB Colours

```css
p {
    color: rgb(50, 50, 50);
}
```

Common properties:

- color: Changes text colour.
- background-color: Changes background colour.
- opacity: Controls element transparency.

## 7. Typography and Text Styling

Typography concerns how text is displayed.

Common properties include:

- font-family
- font-size
- font-weight
- font-style
- line-height
- text-align
- text-decoration
- text-transform
- letter-spacing

Example:

```css
body {
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
}

h1 {
    font-size: 28px;
    font-weight: bold;
    text-align: center;
}
```

A font-family declaration can include fallback fonts
in case the first font is unavailable.

## 8. CSS Units

CSS uses different units to describe dimensions.

### Absolute Unit

- px: CSS pixels.

Example:

```css
p {
    font-size: 16px;
}
```

### Relative Units

- %: Relative to another relevant dimension.
- em: Relative to the computed font size of the element's
  parent for font-size, or the element's own font size
  for many other properties.
- rem: Relative to the root element's font size.
- vw: Relative to the viewport width.
- vh: Relative to the viewport height.

Example:

```css
h1 {
    font-size: 2rem;
}
```

Relative units are useful when building adaptable pages.

## 9. Borders

Borders create visible boundaries around elements.

Example:

```css
fieldset {
    border: 1px solid #cccccc;
}
```

Common border properties:

- border-width
- border-style
- border-color
- border-radius

Example:

```css
button {
    border: none;
    border-radius: 5px;
}
```

## 10. Margin and Padding

Margin and padding control spacing.

### Margin

Margin creates space outside an element's border.

### Padding

Padding creates space between an element's content
and its border.

Example:

```css
section {
    margin: 20px;
    padding: 15px;
}
```

These properties are fundamental to controlling
the appearance and spacing of web pages.

## 11. The CSS Box Model

Every HTML element is represented as a rectangular box.

The box model contains four parts:

1. Content
2. Padding
3. Border
4. Margin

The total width of a content-box element is calculated
as:

Total width =
content width + left/right padding + left/right border
+ left/right margin.

The box-sizing property changes how declared dimensions
are calculated.

Example:

```css
* {
    box-sizing: border-box;
}
```

With border-box, declared width includes content,
padding and border. Margin remains outside the width.

## 12. The CSS Cascade

The cascade determines which CSS declaration is applied
when several declarations target the same element.

Relevant factors include:

- Origin and importance
- Cascade layer
- Specificity
- Source order

For beginner work, remember that more specific selectors
usually take precedence over less specific selectors
when other cascade conditions are equal.

Example:

```css
p {
    color: black;
}

.notice {
    color: red;
}

#warning {
    color: blue;
}
```

If a paragraph has both class="notice" and
id="warning", the ID selector normally wins among
these three ordinary author rules.

Avoid using !important unnecessarily.

## 13. Pseudo-classes

Pseudo-classes style elements in particular states.

Examples:

```css
a:hover {
    color: red;
}

button:hover {
    background-color: darkblue;
}

input:focus {
    border-color: blue;
}
```

Common pseudo-classes:

- :hover
- :focus
- :active
- :checked
- :disabled
- :required

Do not remove keyboard focus indicators without
providing a clear alternative.

## 14. CSS Comments

Comments explain CSS code and are ignored by the browser.

Example:

```css
/* Main page background */
body {
    background-color: #f4f6f9;
}
```

Comments help developers understand the purpose
of different stylesheet sections.

## 15. External Stylesheet Connection

An external stylesheet is connected inside the head
element of an HTML document.

Example:

```html
<head>
    <meta charset="UTF-8">
    <title>SPMS</title>

    <link rel="stylesheet" href="style.css">
</head>
```

The href attribute specifies the stylesheet location.

The path must correctly point to the CSS file.

## 16. Practical Assignment

Create one external stylesheet named style.css.

Use it to style:

- The Day 1 landing page.
- The student registration page.
- The student login page.
- The student profile editing page.

Apply:

- A consistent font family.
- A page background colour.
- Header and footer styling.
- Navigation link styling.
- Heading and paragraph styling.
- Form and fieldset styling.
- Input and textarea styling.
- Button styling.
- Borders, margins and padding.
- Visible keyboard focus indicators.

Do not introduce Flexbox or CSS Grid yet.
Those topics are reserved for Day 4.

## 17. Expected Learning Outcomes

After completing this practical, students should be able to:

1. Explain the purpose of CSS.
2. Distinguish inline, internal and external CSS.
3. Write basic CSS rules.
4. Use element, class, ID and attribute selectors.
5. Apply colours and typography.
6. Control spacing with margin and padding.
7. Explain the CSS box model.
8. Connect one external stylesheet to multiple pages.

## 18. Development Scope

The pages remain static HTML documents.

CSS changes their appearance but does not implement:

- User authentication
- Database operations
- Form submission processing
- Password verification
- Profile updates
- Server-side file uploads

These functions will be addressed in later development stages.
