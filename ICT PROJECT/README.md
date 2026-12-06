# PackPoint

## Project Description

PackPoint is a packaging supplies website for small shops and online sellers. It lists six products with sample prices in Pakistani rupees and includes a sample quote form.

## Technologies Used

- HTML
- CSS

## Group Members

1. [Student 1 name] ([Roll number])
2. [Student 2 name] ([Roll number])
3. [Student 3 name] ([Roll number])

## How to Open the Website

Open `index.html` in your browser. Keep `products.html`, `contact.html`, `css/` and `images/` in the same project folder.

## How the Code Works

- Each page has a `header`, a separate `nav`, a `main` section for the content and a `footer`. All three pages share `css/style.css`.
- The Products page uses CSS Grid. `grid-template-columns: 1fr 1fr 1fr` creates three equal columns for the six products. One media query changes the grid to a single column on narrow screens.
- The Contact page places the form below the business details. Each label's `for` matches the field's `id`. The `required` attribute checks for blanks and `type="email"` checks the email format.
- A valid submission jumps to `#quote-result`. The CSS rule `#quote-result:target` shows the result. The sample form does not send messages or include entered values in the URL.

## Try It

1. Open Home and select **View Products**. Check that all six product images appear.
2. Click **Request a Quote** to go to Contact.
3. Click **Request Quote** with the fields empty, then try again with an invalid email.
4. Use a sample address such as `student@example.com`, complete the other fields, and check that the result appears.
