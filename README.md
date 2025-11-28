# FallenAngelLLM

Your local AI model interface with unlimited possibilities. Load any model, no size limits, complete privacy.

## Features

### 🚀 Core Features
- **Local Model Loading**: Load any AI model from your local storage (.gguf, .bin, .safetensors)
- **No Size Limits**: Upload models of any size without restrictions
- **Default Model**: Pre-configured with DeepHat-V1-7B.Q2_K (UNCENSORED)
- **Complete Privacy**: All processing happens locally on your machine
- **🔥 UNCENSORED**: No content restrictions, no refusals, complete freedom

### 📱 Responsive Design
- **📱 Mobile-First**: Adapts beautifully to phones, tablets, and desktops
- **📟 Breakpoint System**: xs (0-640px), sm (640-768px), md (768-1024px), lg (1024px+), xl (1280px+)
- **🎛 Adaptive Layout**: Content reflows perfectly across all screen sizes
- **📱 Touch Optimized**: Mobile-friendly with 44px minimum touch targets
- **💻 Desktop Enhanced**: Multi-panel layout for large screens
- **🔄 Collapsible Sidebars**: Overlay navigation on mobile, fixed on desktop
- **📐 Responsive Typography**: Text scales appropriately by device
- **🎨 Fluid Components**: All UI elements adapt to screen width

### 🎨 Creative Tools
- **🔥 UNCENSORED Image Generation**: Generate ANY images from text descriptions using Heartsync/Flux-NSFW-uncensored
- **🚫 Complete Freedom**: No content restrictions, no filters, no censorship
- **🔓 Unrestricted Model**: Heartsync/Flux-NSFW-uncensored for unlimited image generation
- **🎨 Multiple Sizes**: Support for various image dimensions
- **🎭 Style Options**: Different image styles and quality settings
- **📦 Batch Generation**: Create multiple images at once
- **💀 Zero Limits**: Generate any type of content without restrictions

### 🔍 Web Search
- **Integrated Search**: Search the web directly from the chat interface
- **Real-time Results**: Get up-to-date information from the internet
- **Multiple Sources**: Comprehensive search results from various sources

### ⚙️ Advanced Features
- **Model Management**: Easy model switching and configuration
- **File Upload**: Support for various file formats and attachments
- **Export/Import**: Save and restore your chat history
- **Theme Switching**: Toggle between dark and light modes
- **Responsive Design**: Works perfectly on desktop and mobile devices

## Technology Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4 with shadcn/ui components
- **State Management**: Zustand for client state, TanStack Query for server state
- **AI Integration**: z-ai-web-dev-sdk for AI capabilities
- **Code Highlighting**: react-syntax-highlighter
- **Markdown**: react-markdown
- **Theme**: next-themes for dark/light mode

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd fallenangel-llm
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

### Loading Models

1. Click the "Load Model" button in the sidebar
2. Select your model file (.gguf, .bin, or .safetensors)
3. The model will be automatically loaded and available for use

### Chatting

1. Type your message in the input field at the bottom
2. Press Enter to send (Shift+Enter for new line)
3. The AI will respond using the selected model

### Image Generation

1. Switch to the "Image" tab in the sidebar
2. Enter a description of the image you want to generate
3. Click "Generate" to create the image
4. Generated images will appear in the sidebar and chat

### Web Search

1. Switch to the "Search" tab in the sidebar
2. Enter your search query
3. Click "Search" to get results
4. Search results will be displayed in the chat

## API Endpoints

### Chat API
- `POST /api/chat` - Send chat messages
- `GET /api/chat` - API information

### Models API
- `GET /api/models` - List available models
- `POST /api/models` - Upload new model
- `DELETE /api/models?id={modelId}` - Delete model

### Images API
- `POST /api/images` - Generate images using Heartsync/Flux-NSFW-uncensored
- `GET /api/images` - API information

### Search API
- `POST /api/search` - Search the web
- `GET /api/search` - API information

## Model Support

### Supported Formats
- **GGUF**: Primary format for quantized models
- **BIN**: Legacy format for some models
- **Safetensors**: Safe and efficient model format

### Model Specifications
- **No Size Limits**: Upload models of any size
- **No Parameter Limits**: Support for models of any parameter count
- **Custom Models**: Load any compatible model format
- **Default Model**: DeepHat-V1-7B.Q2_K pre-configured

## Configuration

### Environment Variables
Create a `.env.local` file in the root directory:

```env
# AI Configuration (if needed)
ZAI_API_KEY=your_api_key_here

# Custom Model Directory (optional)
MODEL_DIRECTORY=./models
```

### Model Directory
Models are stored in the `/models` directory by default. You can change this by modifying the `MODELS_DIR` constant in the API routes.

## Development

### Project Structure
```
src/
├── app/
│   ├── api/          # API routes
│   │   ├── chat/      # Chat API
│   │   ├── models/    # Model management API
│   │   ├── images/    # Image generation API
│   │   └── search/    # Web search API
│   ├── page.tsx       # Main application page
│   ├── layout.tsx     # Root layout with providers
│   └── globals.css    # Global styles
├── components/
│   └── ui/            # shadcn/ui components
└── lib/
    ├── db.ts          # Database utilities
    └── utils.ts       # Utility functions
```

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:push` - Push database schema
- `npm run db:generate` - Generate Prisma client

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue on GitHub
- Check the documentation
- Join our community discussions

## Acknowledgments

- [Next.js](https://nextjs.org/) - The React framework
- [shadcn/ui](https://ui.shadcn.com/) - Beautiful UI components
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [z-ai-web-dev-sdk](https://z.ai/) - AI capabilities
- [Lucide](https://lucide.dev/) - Beautiful icons

---

**FallenAngelLLM** - Your local AI model interface with unlimited possibilities.
