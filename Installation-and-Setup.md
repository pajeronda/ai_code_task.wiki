# Installation & Setup

Getting AI Code Task up and running involves two main steps: installing the custom component and adding the card to your dashboard.

## 📥 Step 1: Installation

### Option A: Via HACS (Highly Recommended)
1. Open **HACS** in your Home Assistant instance.
2. Go to **Integrations**.
3. Click the three dots in the top right corner and select **Custom repositories**.
4. Paste the URL: `https://github.com/pajeronda/ai_code_task`
5. Select **Integration** as the category and click **Add**.
6. Search for "AI Code Task" and click **Download**.
7. **Restart Home Assistant.**

### Option B: Manual Installation
1. Download the [latest release](https://github.com/pajeronda/ai_code_task/releases).
2. Extract the `ai_code_task` folder from the `custom_components` directory in the zip file.
3. Copy this folder into your Home Assistant's `config/custom_components/` directory.
4. **Restart Home Assistant.**

---

## ⚙️ Step 2: Configuration

### Integration Setup
1. Go to **Settings** > **Devices & Services**.
2. Click **Add Integration**.
3. Search for **AI Code Task** and follow the on-screen instructions.
4. (Optional) Configure your preferred AI providers (OpenAI, Gemini, etc.) in their respective integrations first.

### Adding the Lovelace Card
1. Open your dashboard and enter **Edit Mode**.
2. Click **Add Card**.
3. Search for **AI Code Task**.
4. In the card configuration:
   - **Agent:** Select the AI agent you want to use by default.
   - **Initial Path:** (Optional) The folder the file explorer should start in.
5. Save the card.

> [!TIP]
> This card works best in **Panel Mode** (single card view). This gives you the full width for the dual-pane layout, making it much easier to edit code and chat simultaneously.

---

## 🔑 AI Provider Setup

AI Code Task uses Home Assistant's AI TASK platform. To use a specific model, make sure you have the corresponding integration configured:

- **OpenAI:** Requires the [OpenAI Conversation](https://www.home-assistant.io/integrations/openai_conversation/) integration.
- **Google Gemini:** Requires the [Google Generative AI](https://www.home-assistant.io/integrations/google_generative_ai_conversation/) integration.
- **Anthropic:** Requires the [Anthropic](https://www.home-assistant.io/integrations/anthropic/) integration.
- **Ollama:** Requires the [Ollama](https://www.home-assistant.io/integrations/ollama/) integration for local LLMs.
