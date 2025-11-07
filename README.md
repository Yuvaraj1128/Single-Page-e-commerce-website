E-Commerce Platform 

A fully responsive single-page **E-Commerce web application** built using **HTML**, **TailwindCSS**, **Font Awesome**, and **vanilla JavaScript**.  
This project simulates a modern online shopping experience — with authentication, product filtering, cart management, and checkout simulation — all running on the client side.

---

Features

Home Page
- Hero section with a welcome message and “Shop Now” CTA.
- Featured product categories (Electronics, Fashion, Home & Garden).
- Category cards navigate directly to filtered product views.

Authentication
- Simple **Login** and **Sign Up** forms (client-side simulated).
- Uses local storage to store a pseudo JWT-like token.
- Persistent user session until logout.

Products Page
- Dynamic product grid generated via JavaScript.
- **Filters**: category, price range, sorting by name or price.
- **Loading animation** for better user experience.
- Each product includes a name, price, description, and image.
- “Add to Cart” button with success notification.

Cart Page
- Displays all selected products with quantity controls.
- Real-time cart total calculation.
- Option to remove individual items or clear the cart at checkout.
- Persists cart data in local storage across sessions.
- Checkout simulation with login validation.

Additional Features
- Beautiful and responsive design using **Tailwind CSS**.
- Toast-style **notifications** for user feedback.
- **Responsive layout** for desktop and mobile screens.
- Fully functional without a backend.

---

Tech Stack

| Technology | Purpose |
|-------------|----------|
| **HTML5** | Structure and page layout |
| **TailwindCSS** | Styling and responsive design |
| **Font Awesome** | Icons |
| **Vanilla JavaScript (ES6)** | Dynamic functionality and interactivity |
| **LocalStorage API** | Simulated authentication and cart persistence |

---

**Live Demo**
https://aesthetic-lolly-ba490c.netlify.app/
