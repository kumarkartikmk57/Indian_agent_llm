# 🇮🇳 Indian Agent

A custom LLM model based on **Llama 3.1** that provides responses using the **Indian metric system** and contextually relevant information for India.

## 📋 Overview

Indian Agent is specifically designed to:
- Use Indian measurement units (kilometers, kilograms, Celsius, etc.)
- Provide India-centric responses
- Understand Indian context, culture, and requirements
- Convert measurements to Indian standard units automatically

## 🚀 Quick Start

### Prerequisites

- [Ollama](https://ollama.ai/) installed on your system
- Python 3.8 or higher (for Open WebUI)
- pip (Python package manager)

### Installation

#### Step 1: Create the Custom Model

Clone this repository and navigate to the project directory:

```bash
git clone <your-repo-url>
cd indian-agent
```

Compile the model using the provided Modelfile:

```bash
ollama create indian_santa -f Modelfile
```

> **Note:** The model will be registered as `indian_santa` in your local Ollama instance.

#### Step 2: Install Open WebUI

Install Open WebUI using pip:

```bash
pip install open-webui
```

#### Step 3: Launch Open WebUI

Start the Open WebUI server:

```bash
open-webui serve
```

#### Step 4: Access the Interface

Open your web browser and navigate to:

```
http://localhost:8080
```

## 💬 Usage

1. Once Open WebUI is running, you'll see the chat interface
2. Select **indian_santa** from the model dropdown
3. Start chatting! The model will respond using Indian metrics and context

### Example Queries

```
User: What's the weather like if it's 75°F?
Indian Agent: That's approximately 24°C, which is quite pleasant weather in India.

User: I need to drive 50 miles
Indian Agent: That's about 80 kilometers. Depending on traffic conditions...

User: How much is 5 pounds?
Indian Agent: That's approximately 2.27 kilograms or 2270 grams.
```

## 🛠️ Configuration

### Modelfile Structure

The `Modelfile` contains the configuration for the Indian Agent model:

```dockerfile
FROM llama3.1

SYSTEM """
You are Indian Agent, an AI assistant that provides responses 
using the Indian metric system and Indian context.
"""

PARAMETER temperature 0.7
PARAMETER num_ctx 4096
```

### Customization

You can modify the `Modelfile` to:
- Adjust temperature for more/less creative responses
- Change context window size (`num_ctx`)
- Update system instructions
- Add additional parameters

After making changes, recreate the model:

```bash
ollama create indian_santa -f Modelfile
```

## 📊 Features

- ✅ **Indian Metric System**: Automatic conversion to km, kg, °C, etc.
- ✅ **Contextual Awareness**: Understands Indian geography, culture, and norms
- ✅ **Currency Handling**: Works with Indian Rupees (₹)
- ✅ **Date/Time Format**: Uses DD/MM/YYYY format common in India
- ✅ **Local Context**: Provides India-relevant examples and references

## 🔧 Troubleshooting

### Model Not Found
If you get a "model not found" error:
```bash
# List available models
ollama list

# Recreate the model
ollama create indian_santa -f Modelfile
```

### Port Already in Use
If port 8080 is already in use:
```bash
# Use a different port
open-webui serve --port 8081
```

### Open WebUI Installation Issues
```bash
# Upgrade pip first
pip install --upgrade pip

# Install with user flag if permissions issue
pip install --user open-webui
```

## 📝 Project Structure

```
indian-agent/
├── Modelfile           # Model configuration
├── README.md          # This file
└── examples/          # Example conversations (optional)
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### How to Contribute

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built on top of [Ollama](https://ollama.ai/)
- Powered by [Llama 3.1](https://ai.meta.com/llama/)
- UI provided by [Open WebUI](https://github.com/open-webui/open-webui)

## 📞 Support

For issues, questions, or suggestions:
- Open an issue in this repository
- Contact: [your-email@example.com]

## 🔄 Updates

Check for updates regularly:

```bash
# Update Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Update Open WebUI
pip install --upgrade open-webui
```

---

**Made with ❤️ for the Indian developer community**
