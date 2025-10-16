# 🧠 Mini ChatGPT Local

A minimal **local ChatGPT-style web app** powered by **Ollama** and **Express.js**.  
Ask natural language questions and get responses directly from a local model (e.g., *mistral*) — all running on your own machine.

---

## 🚀 Features

- Clean, dark-themed chat interface (HTML + CSS + JS)
- Express.js backend with a `/ask` endpoint
- Connects to **Ollama** (running locally at `127.0.0.1:11434`)
- Live typing effect for model responses
- Simple setup — no API keys, no cloud dependencies

---

## 🧩 Project Structure

```
project-root/
├── index.html         # Frontend UI
├── style.css          # Stylesheet (dark mode theme)
├── scripts.js         # Client-side logic
├── server.js          # Express backend server
├── package.json       # Node dependencies
└── package-lock.json  # Dependency lockfile
```

---

## ⚙️ Installation & Setup

### 1. Install Ollama
Download and install Ollama from:  
👉 [https://ollama.ai](https://ollama.ai)

Then pull your desired model (e.g., mistral):

```bash
ollama pull mistral
```

---

### 2. Clone This Repository

```bash
git clone https://github.com/yourusername/mini-chatgpt-local.git
cd mini-chatgpt-local
```

---

### 3. Install Dependencies

```bash
npm install
```

---

### 4. Run the Server

```bash
node server.js
```

The console should show:

```
✅ Mini ChatGPT running at http://localhost:3000
👉 ensure ollama is running and mistral is pulled
```

---

### 5. Open the App

Visit [http://localhost:3000](http://localhost:3000) in your browser.  
You’ll see a simple interface where you can type questions and get responses.

---

## 🧠 How It Works

- **Frontend (index.html + scripts.js)**  
  Collects user input and sends it as JSON to `/ask` via `fetch()`.

- **Backend (server.js)**  
  Uses Express to forward the prompt to Ollama’s local API:
  ```
  POST http://127.0.0.1:11434/api/generate
  ```
  Then returns the model’s response to the browser.

---

## 🧱 Dependencies

| Package | Purpose |
|----------|----------|
| `express` | Web server framework |
| `cors` | Enable cross-origin access |
| `node >= 18` | Required for `fetch` in Node.js |

---

## ⚠️ Common Issues

### ❌ “Could not connect to Ollama”
Ensure:
- Ollama is running: `ollama serve`
- The model (`mistral`) is downloaded
- The API is reachable at `http://127.0.0.1:11434`

### ❌ “Network error 502”
Ollama might not be running or crashed — restart it and reload the page.

---

## 🐳 Run with Docker

You can containerize and run this app using Docker.

### 1. Create a `Dockerfile`

```dockerfile
# Use official Node image
FROM node:18

# Set working directory
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the app
COPY . .

# Expose port 3000
EXPOSE 3000

# Start the app
CMD ["node", "server.js"]
```

### 2. Build and Run

```bash
docker build -t mini-chatgpt-local .
docker run -p 3000:3000 mini-chatgpt-local
```

Make sure Ollama is running locally on your host machine (`127.0.0.1:11434`).

If you want the container to access Ollama running on the host, you may need to run:

```bash
docker run -p 3000:3000 --network host mini-chatgpt-local
```

---

## 🧪 Customization

- Change the model in `server.js`:
  ```js
  const MODEL = "llama3" // or "gemma", "mistral", etc.
  ```
- Edit the typing speed in `scripts.js`:
  ```js
  }, 10) // milliseconds per character
  ```
- Update styles freely in `style.css`.

---

## 📜 License

MIT License © 2025
