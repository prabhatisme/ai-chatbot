# Next.js AI Chatbot

A modern AI-powered chatbot built with [Next.js](https://nextjs.org/), [Vercel AI SDK](https://sdk.vercel.ai/docs), and [OpenAI API](https://openai.com/). The UI is crafted using [shadcn/ui](https://ui.shadcn.com/) components for a clean and responsive experience.

---

## 🚀 Features

- Conversational AI powered by OpenAI (GPT models)
- Real-time chat interface
- Responsive and accessible UI with shadcn/ui
- Environment-based configuration for API keys
- Easy local development and deployment

---

## 🛠️ Tech Stack

- **Framework:** Next.js (App Router)
- **AI SDK:** Vercel AI SDK
- **LLM Provider:** OpenAI API
- **UI:** shadcn/ui, Tailwind CSS
- **Language:** TypeScript

---

## 📂 Folder Structure

```
/nextjs-ai-chat
├── app/                # Next.js app directory (routes, pages, API)
├── components/         # Reusable UI components
├── lib/                # Utility functions and API integrations
├── public/             # Static assets
├── styles/             # Global styles (Tailwind, etc.)
├── .env.local          # Environment variables (not committed)
├── README.md
└── package.json
```

---

## ⚙️ Setup & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/nextjs-ai-chat.git
   cd nextjs-ai-chat
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   - Create a `.env.local` file in the root directory.
   - Add your OpenAI API key:
     ```
     OPENAI_API_KEY=your-openai-api-key
     ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🐳 Run with Docker

You can run this project in a Docker container:

```bash
# Build the Docker image
docker build -t nextjs-ai-chat .

# Run the container (make sure to set your OpenAI API key)
docker run -p 3000:3000 -e OPENAI_API_KEY=your-openai-api-key nextjs-ai-chat
```

You can also use a `.env.local` file, but for Docker, it's recommended to pass environment variables with `-e`.

---

## 📝 Customization

- Update the UI by editing components in `/components`.
- Change system prompts or model parameters in `/lib` or API route files.
- Extend chat features as needed.

---

## 🚀 Deploy to Vercel

You can deploy this project to [Vercel](https://vercel.com/) with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/your-username/nextjs-ai-chat&env=OPENAI_API_KEY)

1. Click the button above.
2. Set your `OPENAI_API_KEY` in the Vercel dashboard when prompted.
3. After deployment, your chatbot will be live!

---

## 📚 References

- 🔗 [Next.js Documentation](https://nextjs.org/docs)
- 🔗 [Vercel AI SDK](https://sdk.vercel.ai/docs)
- 🔗 [OpenAI API](https://platform.openai.com/docs)
- 🔗 [shadcn/ui](https://ui.shadcn.com/)
- 🔗 [Tailwind CSS](https://tailwindcss.com/)

---

## 📄 License

MIT