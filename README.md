<div align="center">
<img width="1200" height="475" alt="GenAI Slingshot Banner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# GenAI Slingshot 🎯🤖

**An AI-Powered Bubble Shooter Game with Real-Time Strategic Analysis**

---

## 📋 Project Information

- **Project Name:** GenAI_slingshot
- **Course:** AI for Games
- **Institution:** Polytechnique Sousse
- **Academic Year:** 2025-2026
- **Authors:**
  - **Aymen Mabrouk** ([GitHub](https://github.com/AymenMB))
  - **Mohamed Amine Ben Charrada**

---

## 🎮 What is GenAI Slingshot?

GenAI Slingshot is an innovative **bubble shooter game** that combines classic arcade gameplay with cutting-edge **AI technology**. Using **hand gesture controls** via webcam and **Google Gemini 3 Flash** for real-time strategic analysis, this game demonstrates the practical application of AI in gaming.

### Key Features

- 🤚 **Gesture-Based Controls:** Play using hand gestures detected through your webcam (MediaPipe Hands)
- 🧠 **AI Strategic Assistant:** Google Gemini 3 Flash analyzes the game board and provides tactical recommendations
- 🎨 **Beautiful Material Design:** Polished UI with gradient bubbles and smooth animations
- 📊 **Real-Time Debugging:** Live visualization of AI decision-making process
- 🏆 **Dynamic Scoring System:** Points vary based on bubble color rarity (100-500 points)

---

## 🎯 How to Play

1. **Setup:** Allow camera permissions when prompted
2. **Controls:** 
   - Make a **pinch gesture** (thumb + index finger) near the slingshot ball
   - **Pull back** to aim (you'll see the slingshot band stretch)
   - **Release** to shoot
3. **Objective:** Match 3+ bubbles of the same color to pop them
4. **AI Assistance:** The AI will analyze the board and recommend the best shots with visual indicators

### Scoring System

| Color  | Points per Bubble | Strategy                          |
|--------|-------------------|-----------------------------------|
| 🔴 Red    | 100              | Common - Easy combos             |
| 🔵 Blue   | 150              | Medium value                     |
| 🟢 Green  | 200              | Good scoring opportunity         |
| 🟡 Yellow | 250              | High value target                |
| 🟣 Purple | 300              | Premium scoring                  |
| 🟠 Orange | 500              | **Rare - Highest value!**        |

---

## 🚀 Run Locally

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **Webcam** (required for hand tracking)
- **Google Gemini API Key** ([Get one here](https://aistudio.google.com/app/apikey))

### Installation Steps

1. **Clone or navigate to the project directory:**
   ```bash
   cd "d:\cycleing\5eme\ai for games 2"
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure API Key:**
   - Open [.env.local](.env.local)
   - Replace `PLACEHOLDER_API_KEY` with your actual Gemini API key:
     ```
     GEMINI_API_KEY=your_actual_api_key_here
     ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```

5. **Open in browser:**
   - Navigate to `http://localhost:3000`
   - **Important:** Use a **desktop browser** (mobile not supported due to webcam requirements)

---

## 🏗️ Project Architecture

### Technology Stack

- **Frontend Framework:** React 19 + TypeScript
- **Build Tool:** Vite 6
- **AI Model:** Google Gemini 3 Flash Preview
- **Computer Vision:** MediaPipe Hands
- **Styling:** TailwindCSS + Custom Canvas Rendering
- **Icons:** Lucide React

### File Structure

```
GenAI_slingshot/
├── components/
│   └── GeminiSlingshot.tsx    # Main game component
├── services/
│   └── geminiService.ts       # AI integration logic
├── types.ts                   # TypeScript type definitions
├── App.tsx                    # Root component
├── index.tsx                  # React entry point
├── index.html                 # HTML template
├── vite.config.ts             # Vite configuration
├── package.json               # Dependencies
├── .env.local                 # API key (DO NOT COMMIT)
└── README.md                  # This file
```

### How It Works

#### 1. **Hand Tracking** (MediaPipe)
   - Detects hand landmarks in real-time via webcam
   - Calculates pinch distance between thumb and index finger
   - Triggers slingshot mechanics when pinch threshold is met

#### 2. **Game Physics**
   - Custom collision detection system
   - Bubble placement using hexagonal grid logic
   - Match-3 algorithm with cluster detection
   - Particle effects for visual feedback

#### 3. **AI Strategic Analysis** (Gemini 3 Flash)
   - Captures game state as screenshot
   - Sends compressed image + game context to Gemini API
   - Receives JSON response with:
     - Recommended color to shoot
     - Target coordinates (row, col)
     - Strategic rationale
   - Displays visual aiming guide on canvas

#### 4. **Rendering Pipeline**
   - Canvas-based rendering with mirror effect for natural hand tracking
   - Gradient-based bubble rendering for 3D effect
   - Real-time debug panel showing AI decision process

---

## 🧠 AI Integration Details

### Gemini 3 Flash Features

- **Multimodal Input:** Processes both image (game screenshot) and text (game state context)
- **Structured Output:** Returns JSON with strategic recommendations
- **Low Latency:** Optimized for real-time gameplay (typically 200-600ms response time)

### Prompt Engineering

The AI receives:
1. **Visual Data:** Compressed game screenshot (480px width, JPEG 0.6 quality)
2. **Game Context:** List of all valid target clusters with metadata:
   - Color and point values
   - Cluster sizes
   - Row/column positions
3. **Scoring Rules:** Point system for prioritization
4. **Danger Level:** Warning if bubbles are near bottom

### Example AI Response

```json
{
  "message": "Target the Orange Cluster",
  "rationale": "This clears 4 high-value bubbles and drops isolated groups below.",
  "recommendedColor": "orange",
  "targetRow": 3,
  "targetCol": 7
}
```

---

## 🐛 Debugging Features

The right panel displays:
- **AI Status:** Whether the AI is currently analyzing
- **Vision Input:** The screenshot sent to Gemini
- **Prompt Context:** The exact text prompt with game state
- **Response Latency:** Time taken for AI to respond
- **Raw Response:** Unprocessed AI output
- **Parsed JSON:** Structured data extracted from response

---

## 📦 Available Scripts

| Command         | Description                          |
|----------------|--------------------------------------|
| `npm run dev`  | Start development server (port 3000) |
| `npm run build`| Build for production                 |
| `npm run preview` | Preview production build          |

---

## 🔐 Security Note

**⚠️ Never commit your `.env.local` file to version control!**

The `.gitignore` file should include:
```
.env.local
.env
```

---

## 🎓 Educational Value

This project demonstrates:

1. **Computer Vision:** Real-time hand tracking for game control
2. **AI Integration:** Multimodal AI for strategic game analysis
3. **Game Development:** Physics, collision detection, and state management
4. **Real-Time Systems:** Optimizing for low-latency AI responses
5. **UI/UX Design:** Creating intuitive interfaces for AI-assisted gameplay

---

## 🤝 Contributing

This is an academic project, but we welcome feedback and suggestions!

---

## 📄 License

This project uses the Apache-2.0 License as indicated in source files.

---

## 🙏 Acknowledgments

- **Google AI Studio** for Gemini API access
- **MediaPipe** for hand tracking technology
- **Polytechnique Sousse** for supporting innovative AI education

---

**Enjoy playing GenAI Slingshot! 🎮🚀**

