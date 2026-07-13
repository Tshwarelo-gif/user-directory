User Directory

A small React app built for a self-study assignment on data fetching, forms, and controlled components.
It fetches a list of users from JSONPlaceholder, displays each user's name, email, and company, and lets you filter the list live by typing into a search box. A bonus form lets you add a new user to the top of the list without a page refresh.

Live demo
Add your deployed Vercel/Netlify URL here once deployed, e.g.
https://user-directory-yourname.vercel.app

Features
Data fetching — useEffect fetches the user list once on mount and stores it with useState. Loading and error states are handled explicitly.
Controlled search — the search <input> is fully controlled (value + onChange backed by useState), so the list filters as you type with no page refresh.
Empty state — shows "No users found." when the search term doesn't match anyone.
Bonus: Add User form — a controlled form (name + email) that adds a new user card to the top of the list purely in local state (no server write, since JSONPlaceholder doesn't persist changes).


Project structure
src/
  components/
    SearchBar.jsx      # controlled search input
    UserCard.jsx        # renders one user's name/email/company
    UserList.jsx         # renders the list, or "No users found."
    AddUserForm.jsx     # bonus: controlled form to add a user locally
  App.jsx                # fetches data, owns state, wires everything together
  App.css                # styling
  main.jsx               # React entry point

The app follows a simple top-down data flow: App owns all state (users, searchTerm, localUsers) and passes data and callbacks down as props. Child components stay "dumb" and don't manage their own copies of shared state — this is what makes the search input and the add-user form controlled components.
Getting started
bashnpm install
npm run dev
Then open the local URL Vite prints (usually http://localhost:5173).

Build for production

bashnpm run build
npm run preview

Deployment

This app is a static Vite build, so it deploys easily to either:

Vercel
Push this repo to GitHub.
Import it at vercel.com/new.
Framework preset: Vite. Build command: npm run build. Output directory: dist.


Netlify
Push this repo to GitHub.
Import it at app.netlify.com.
Build command: npm run build. Publish directory: dist.


Notes / challenges
JSONPlaceholder's /users endpoint doesn't actually persist new users, so the "Add User" bonus feature adds the new user to local component state only, at the top of the list — it will disappear on refresh. This is called out in the code with a comment.
The fetch effect uses an isCancelled flag in its cleanup function to avoid calling setState if the component unmounts before the request resolves.
Search filtering and the combined (local + fetched) user list are memoized with useMemo so they're only recalculated when their inputs actually change.
