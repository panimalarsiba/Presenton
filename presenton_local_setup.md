# Presenton Local Setup (Linux + Docker)

## 1. Prerequisites
- Docker installed and running:
  ```bash
  docker info > /dev/null && echo "Docker is ready"
  ```
- A valid AI provider API key (Google Gemini or OpenAI) **or** a ChatGPT / Presenton Cloud account.

## 2. Create Local Directory & Data Folder
```bash
mkdir -p ~/presenton-local && cd ~/presenton-local
mkdir -p app_data
```

## 3. Start Presenton Container

### First-time run (fresh container)
```bash
docker run -it --name presenton -p 5001:80 -v "./app_data:/app_data" ghcr.io/presenton/presenton:latest
```

### If the container name `presenton` already exists
Start the existing container:
```bash
cd ~/presenton-local && docker start -ai presenton
```

Or remove and recreate it cleanly:
```bash
cd ~/presenton-local && docker rm -f presenton && docker run -it --name presenton -p 5001:80 -v "./app_data:/app_data" ghcr.io/presenton/presenton:latest
```

## 4. Open the Web App
Open your browser and go to:
- **Main app:** `http://localhost:5001`
- **Upload / create slides:** `http://localhost:5001/upload`
- **Settings (API keys & providers):** `http://localhost:5001/settings`

## 5. Configure AI Provider (Step 1 of 4)
1. Under **Text Generation Settings**, select **AI Providers** (or **ChatGPT** / **Presenton Cloud**).
2. Match the **Provider** dropdown to your API key:
   - **Google Gemini key** -> Select **Google**, paste key (no extra spaces), choose a Gemini Flash model (e.g., `models/gemini-2.0-flash`).
   - **OpenAI key** -> Select **OpenAI**, paste key starting with `sk-` (make sure prepaid credits are active in OpenAI billing).
3. Click **Continue to image provider**, complete setup, and save.

## 6. Generate Your First Presentation
1. Go to `http://localhost:5001/upload`.
2. Choose **Standard** (or **Smart**) mode, slide count, and language.
3. Enter your **Presentation brief** (or click the paperclip icon to attach a document).
4. Click the purple arrow (`→`) to generate your outline, review slides, and export as PPTX or PDF.

## 7. Quick Troubleshooting
- **`Conflict. The container name "/presenton" is already in use`**: Run `docker start -ai presenton` or `docker rm -f presenton` before `docker run`.
- **`Invalid API key. Please verify your API key and try again.`**: Open `http://localhost:5001/settings`, confirm the provider matches the key you pasted (Google vs. OpenAI), remove any extra spaces, and save again.