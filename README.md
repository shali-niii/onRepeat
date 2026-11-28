onRepeat 🎵

Find your people, one song at a time.

onRepeat is a voice-first social discovery platform that helps people connect through shared musical interests, even when they come from different linguistic and cultural backgrounds.

Music is a universal conversation starter. onRepeat uses voice-based onboarding to understand a person’s musical preferences, builds their unique Music DNA, and discovers people they might connect with based on musical compatibility.

💡 The Problem

Moving to a new city, college, or workplace often means meeting people from different linguistic and cultural backgrounds. Starting conversations and finding common interests can be difficult.

People may not speak the same language, but they might love the same artists, songs, genres, or moods.

🚀 Our Solution

onRepeat turns music preferences into meaningful social connections.

How it works

1. Speak naturally: Describe your favourite songs, artists, genres, languages, and listening habits through voice.
2. Discover your Music DNA: The application extracts and organises your musical preferences.
3. Find your people: A compatibility engine identifies people with similar or complementary musical interests.
4. Understand the connection: Discover why you might vibe with someone through shared artists, genres, moods, and listening habits.
5. Connect: Start conversations using music-based icebreakers and recommendations.

✨ Key Features

* Voice-first music preference onboarding.
* Personalised Music DNA profiles.
* Explainable music compatibility scoring.
* Discovery of people with shared and complementary interests.
* Music-based conversation starters.

🛠️ Technology Stack

To be updated as implementation progresses.

* Frontend: React + Vite
* Styling: Tailwind CSS
* Backend: Node.js + Express
* Database: Supabase / PostgreSQL
* AI: Optional LLM-based preference extraction
* Voice: Wispr Flow integration (subject to supported integration method)
* Containerisation: Docker

🏗️ Project Structure

onRepeat/
├── frontend/
├── backend/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md

⚙️ Getting Started

Prerequisites

* Git
* Docker and Docker Compose

Run with Docker

git clone <YOUR_PUBLIC_GITHUB_REPOSITORY_URL>
cd onRepeat
docker compose up --build

Open the application at:

http://localhost:3000

The port will be updated to match the final Docker configuration.

Environment Variables

The application is designed to start without external API keys. Optional integrations may require environment variables.

See .env.example for the supported configuration.

🔐 Privacy and Safety

Music preferences and voice input should be handled responsibly. Users should know what information is collected and how it is used. Any voice-processing or AI integrations will be documented as the implementation develops.

🎯 Vision

We believe music can bring people together beyond language, geography, and cultural boundaries.

Different languages. Different playlists. One connection.

⸻

Built for the India Runs on Voice hackathon.
