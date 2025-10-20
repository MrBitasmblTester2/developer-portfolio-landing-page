# developer-portfolio-landing-page — Developer Portfolio Landing Page

Description
Responsive landing page showcasing a junior developer's profile with Hero, About, Projects, and Contact sections using Tailwind CSS.

## Tech Stack
- Tailwind CSS

## Requirements
- Hero section with developer name, title, and CTA button (use Tailwind utility classes like `text-5xl`, `flex`, `items-center`)
- About Me section with paragraph and image (use an `img` placeholder and `p` tags, center with `mx-auto`)
- Projects section showing 3 featured projects (use grid classes for layout and gap utilities)
- Contact section with name, email, and message fields (use `form` tags and `input`/`textarea` elements styled with Tailwind)
- Mobile responsive layout (use Tailwind's responsive prefixes like `sm:`, `md:`, `lg:`)
- Add simple animations on scroll or button hover (leverage Tailwind's `hover:` and `transition` utilities)
- Use a CSS framework (Tailwind CSS) for styling (apply utility-first classes consistently)
- Deploy the page on GitHub Pages or Vercel (use GitHub Pages or Vercel CLI for deployment)

## Installation
1. Clone the repository:
   bash
   git clone https://github.com/your-username/developer-portfolio-landing-page.git
   cd developer-portfolio-landing-page
   
2. Install dependencies:
   bash
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   
3. Configure `tailwind.config.js`:
   js
   module.exports = {
     content: ['./src/**/*.{html,js}'],
     theme: { extend: {} },
     plugins: [],
   };
   
4. Create your CSS entry file `src/input.css`:
   css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   
5. Add build scripts to `package.json`:
   
   "scripts": {
     "dev": "npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch",
     "build": "npx tailwindcss -i ./src/input.css -o ./dist/output.css --minify"
   }
   
6. No environment variables are required for this static landing page.

## Usage
1. Start the development server:
   bash
   npm run dev
   
2. Open `index.html` in your browser to view the landing page locally.
3. Build for production:
   bash
   npm run build
   
4. Deploy the contents of the `dist` folder to GitHub Pages or Vercel.

## Implementation Steps
1. Initialize a new Git repository and install Tailwind CSS via npm.
2. Set up `tailwind.config.js` to include the HTML folder in the content path.
3. Create an `index.html` file with a basic HTML5 template and link the generated `output.css`.
4. Build the Hero section: use `text-5xl`, `flex`, `items-center`, and a CTA button with `hover:` and `transition` classes.
5. Add the About Me section: include an `img` placeholder, a centered paragraph with `mx-auto`, and responsive padding.
6. Create the Projects section: set up a 3-column grid on desktop (`md:grid-cols-3`) with `gap-6` and placeholder cards.
7. Build the Contact section: add a `form` with `input` for name/email and a `textarea` for the message, styled with Tailwind form utilities.
8. Implement responsiveness: test breakpoints with `sm:`, `md:`, and `lg:` prefixes to adjust layout on small and larger screens.
9. Add simple animations: use `hover:scale-105`, `transition`, and `animate` classes for buttons and cards.
10. Deploy the built `dist` folder to GitHub Pages or Vercel using their CLI tools.

(Optional) ## API Endpoints
No API endpoints are required or implied for this static landing page application.