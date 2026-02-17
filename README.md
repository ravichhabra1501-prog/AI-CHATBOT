# AI-CHATBOT

A conversational AI chatbot application built with React, TypeScript, and Supabase.

## Project Features

- Real-time chat interface with streaming responses
- OpenAI integration for intelligent conversations
- Responsive UI built with shadcn-ui components
- Supabase backend for authentication and data storage

## How can I edit this code?

**Use your preferred IDE**

You can clone this repo and work locally with your preferred code editor. Push your changes to GitHub to keep the repository updated.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with .

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

You can deploy this project to various platforms:

- **Netlify**: Connect your GitHub repo for automatic deployments
- **Vercel**: Similar to Netlify, supports serverless functions
- **Heroku**: Deploy with Procfile configuration
- **AWS/Azure**: Use containerization or their respective deployment services

## Environment Variables

Make sure to set the following environment variables:

- `VITE_SUPABASE_URL`: Your Supabase project URL
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Your Supabase public API key
- `OPENAI_API_KEY`: Your OpenAI API key (for Supabase Edge Functions)
  "# AI-CHATBOT"
