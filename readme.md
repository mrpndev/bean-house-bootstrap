# Challenge: Build a Responsive Coffee Shop Landing Page with Bootstrap

## Objective

Build a responsive landing page for a fictional coffee shop using:

- HTML
- CSS
- Flexbox
- Bootstrap

The main goal of this challenge is to get comfortable using **Bootstrap's prebuilt components, grid system, and utility classes**.

**Do not use JavaScript.**

---

# Scenario

A local coffee shop called **Bean House** is launching a seasonal drink:

## Maple Cinnamon Latte

Create a landing page advertising the drink and the coffee shop.

---

# Requirements

## 1. Bootstrap Navbar

Use Bootstrap's **Navbar component**.

Your navbar should contain:

- Bean House as the brand
- Home
- Menu
- About
- Contact

Use Bootstrap classes to control:

- Background color
- Text color
- Spacing

You do not need to make the mobile hamburger button functional since that requires JavaScript.

---

## 2. Hero Section

Create a large hero section containing:

- Heading: `Maple Cinnamon Latte`
- Short description
- `Order Now` button
- Placeholder image

Example description:

> Rich espresso, steamed milk, maple syrup, and a touch of cinnamon.

Use Bootstrap's **Grid System** so that:

### Large screens

The text and image appear next to each other.

### Small screens

The text and image stack vertically.

Use Bootstrap classes such as:

```html
container
row
col
col-md-6
```

---

## 3. Features Section

Create a section titled:

## Why You'll Love It

Use Bootstrap's **Card component** to create three cards.

Each card should include:

- Image
- Card title
- Card text
- Button

Suggested cards:

### Fresh Ingredients

Made with simple, high-quality ingredients.

### Locally Roasted

Our espresso beans are roasted locally every week.

### Made to Order

Every drink is prepared fresh when you order.

Use the Bootstrap Grid System so that:

- Cards appear side-by-side on larger screens
- Cards stack on smaller screens

---

## 4. About Section

Create an **About Bean House** section.

Include:

- Heading
- Two short paragraphs
- Placeholder image

Use Bootstrap's Grid System to create two columns.

Example:

```html
<div class="row">
    <div class="col-md-6">
        <!-- Text -->
    </div>

    <div class="col-md-6">
        <!-- Image -->
    </div>
</div>
```

Make sure the columns stack naturally on smaller screens.

---

## 5. Customer Review

Use Bootstrap's **Card component** to create one customer review.

Include:

- Customer name
- Short review
- Five star characters

Example:

```text
★★★★★
```

Center the review inside the page.

---

## 6. Call to Action

Create a section encouraging users to visit the coffee shop.

Include:

- Heading
- Short paragraph
- Bootstrap button

Example:

## Come Try It Today

Stop by Bean House and try our Maple Cinnamon Latte while it's available.

Use Bootstrap utility classes to:

- Center the text
- Add padding
- Add a background color

---

## 7. Footer

Create a footer containing:

- Bean House
- Copyright
- Instagram
- Facebook
- TikTok

Use Bootstrap utility classes to control:

- Background color
- Text color
- Padding
- Alignment
- Spacing

---

# Bootstrap Requirements

Your page must use Bootstrap's:

- Navbar
- Grid System
- Cards
- Buttons
- Containers

You should also use Bootstrap utility classes for:

- Margin
- Padding
- Text alignment
- Background colors
- Text colors
- Flexbox
- Borders
- Rounded corners
- Shadows

Examples:

```html
mt-5
mb-4
p-4
text-center
bg-dark
text-white
d-flex
justify-content-center
gap-3
rounded
shadow
```

---

# Custom CSS

You may create your own CSS file, but try to keep custom CSS minimal.

Before writing custom CSS, ask yourself:

> Can Bootstrap already do this?

Use Bootstrap classes whenever possible.

Custom CSS is appropriate for things like:

- Custom colors
- Specific image sizing
- Small visual adjustments
- Hover effects

---

# Images

You may use placeholder images:

```text
https://placehold.co/600x400
```

Example:

```html
<img
    src="https://placehold.co/600x400"
    class="img-fluid rounded"
    alt="Maple Cinnamon Latte"
>
```

Notice the Bootstrap classes:

```html
img-fluid
rounded
```

---

# Bonus Challenges

If you finish early:

### Bonus 1

Add Bootstrap **Badges** to the feature cards.

Examples:

- Popular
- Local
- Seasonal

### Bonus 2

Use a Bootstrap **Alert** near the top of the page:

> Seasonal Drink — Available for a limited time!

### Bonus 3

Add another row of Bootstrap cards for:

## Customer Favorites

### Bonus 4

Experiment with Bootstrap classes such as:

```html
shadow
shadow-sm
shadow-lg
rounded-pill
btn-outline-dark
border
border-2
fw-bold
display-4
lead
```

---

# Submission Checklist

Before submitting, verify that your page:

- Uses Bootstrap Navbar
- Uses Bootstrap Grid
- Uses Bootstrap Cards
- Uses Bootstrap Buttons
- Uses Bootstrap utility classes
- Is responsive
- Stacks content correctly on smaller screens
- Uses minimal custom CSS
- Does not use JavaScript
- Looks clean and consistent
