CSS (Cascading Style Sheets) is used to style HTML elements. It works by applying properties (attributes) to selected elements using selectors.

This example demonstrates:

CSS selectors (element, class, ID, multiple selectors)

Font properties (font-family, font-size, font-weight, line-height)

Background colors and styling

1️⃣ CSS Attributes (Properties)

Attributes (or properties) define how elements look or behave.

Examples from the code above:

1.color → Sets text color (e.g., h1 { color: blue; })

2.background-color → Sets background color (e.g., p { background-color: blueviolet; })

3.font-size → Sets size of text (e.g., h1 { font-size: 24px; })

4.font-family → Sets font type (e.g., h1 { font-family: 'Times New Roman', serif; })

5.font-weight → Sets thickness of text (e.g., h1 { font-weight: 100; })

6.line-height → Spacing between lines (e.g., h1 { line-height: 30px; })

7.width → Element width (e.g., h1, article { width: 550px; })

8.padding → Space inside element (e.g., p { padding: 10px; })

Tip: CSS attributes are always written as property: value; inside a CSS rule.

2️⃣ CSS Selectors

Selectors define which HTML elements the styles should apply to.

Examples from the code above:

1.Element Selector:
Styles all elements of a type, e.g., h1 { ... } or p { ... }

2.ID Selector:
Styles the element with a specific ID, e.g., #para { ... }

3.Class Selector:
Styles all elements with a specific class, e.g., .paraclass { ... }

4.Multiple Selectors:
Apply same style to multiple elements, e.g., h1, article { width: 550px; }

Inline style:
Can override other selectors for a single element, e.g.,
<p style="background-color: azure;">...</p>

3️⃣ How Attributes & Selectors Work Together

Selector chooses the element(s)

Attributes define the appearance or behavior

Example:

h1 {
    color: blue;      /* text color */
    font-size: 24px;  /* text size */
}

#para {
    background-color: bisque;  /* background color */
    padding: 10px;
}

.paraclass {
    font-weight: bold;         /* text weight */
    color: aquamarine;         /* text color */
}
