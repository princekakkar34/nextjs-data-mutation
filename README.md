# NextPosts

A social media feed built with **Next.js 16, React 19 and TypeScript**. Users can create posts with images and like them, with the interface responding instantly while changes are saved on the server.

I built this as a learning project to explore data mutations in modern Next.js.

## Features

- Create posts with a title, description and image upload
- Like and unlike posts with instant visual feedback
- Browse the latest posts on the home page, or all posts in the feed
- Server-side form validation with clear error messages
- Loading and error states for a smoother experience
- Responsive, dark-themed design

## Tech Stack

| Area          | Technology              |
| ------------- | ----------------------- |
| Framework     | Next.js 16 (App Router) |
| UI            | React 19, CSS           |
| Language      | TypeScript              |
| Database      | SQLite (better-sqlite3) |
| Image hosting | Cloudinary              |

## Technical Highlights

- **Server Actions** handle post creation and likes without separate API routes.
- **Server Components** read directly from the database, while Client Components handle interactivity.
- **Optimistic UI** with `useOptimistic` updates likes before the server responds.
- **Form state** is managed with `useActionState`.
- **Cache revalidation** with `revalidatePath` refreshes the feed after changes.
- **Suspense** shows fallback content while data loads.

## Getting Started

**Prerequisites:** Node.js 20.9+ and a [Cloudinary](https://cloudinary.com) account.

```bash
git clone https://github.com/princekakkar34/nextjs-data-mutation.git
cd nextjs-data-mutation
npm install
```

Create a `.env.local` file in the root directory:

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Start the development server:

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000). The database and demo users are created automatically on first run.

For a production build, run `npm run build` followed by `npm start`.

## Project Structure

```
app/          Pages and layouts (home, feed, new post)
components/   Reusable UI components
actions/      Server Actions for creating and liking posts
lib/          Database queries, image upload and formatting
public/       Static assets
```

## Current Limitations

There is no authentication yet, so posts and likes are assigned to demo users.
