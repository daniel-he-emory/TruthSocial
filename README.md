# Truth Social Financial Signal Tracker

An AI-powered financial signal analysis tool designed to help traders quickly determine if high-profile political posts have market-moving potential.

## Features

- **AI-Powered Analysis**: Uses Google's Gemini 2.0 Flash to analyze post content
- **Real-time Signal Detection**: Instant analysis with visual and audio alerts
- **Market Impact Assessment**: Identifies affected sectors, sentiment, and confidence levels
- **Signal History**: Maintains a running log of all analyzed posts
- **Dark Mode UI**: Professional trader-focused interface built with Tailwind CSS

## How It Works

1. Enter your Gemini API key
2. Paste the text of a Truth Social post
3. Click "Analyze Post"
4. Receive instant AI analysis with:
   - Market-moving assessment
   - Confidence level (Low/Medium/High)
   - Sentiment analysis (Positive/Negative/Neutral/Mixed)
   - Affected market sectors
   - Detailed reasoning

## Setup

### Prerequisites

- A modern web browser
- Google Gemini API key (get one at [Google AI Studio](https://aistudio.google.com/apikey))

### Installation

1. Clone this repository or download `index.html`
2. Open `index.html` in your web browser
3. Enter your Gemini API key
4. Start analyzing posts!

## Usage

Simply paste any post text into the textarea and click "Analyze Post". The AI will determine if the content is market-moving or just noise.

**High Signal Posts** will:
- Trigger an audio ping
- Display with a colored border based on sentiment
- Show affected market sectors
- Include confidence levels

**Noise Posts** will:
- Display with a muted appearance
- Explain why they're not market-moving

## Technology Stack

- **Frontend**: Pure HTML5 + JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **AI Model**: Google Gemini 2.0 Flash
- **Audio**: Tone.js

## License

MIT License - Feel free to use and modify as needed.
