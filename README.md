# The Block

A hyperlocal neighborhood sharing platform where residents can lend tools, 
borrow items, and offer services to people nearby.

## Overview

The Block makes it easy for neighbors to share resources instead of buying 
things they'll use once. Users can browse listings on an interactive map or 
card view, message listing owners, save favorites, and create their own 
listings with AI-assisted descriptions — all within a trusted, community-first 
platform.

## What We Built

My team and I designed and shipped a full-stack web application end-to-end:

- Built a Node.js/Express REST API with JWT authentication, MongoDB Atlas, 
  and full CRUD functionality for listings, users, messaging, and saved items
- Independently implemented an AI-powered chat assistant and automated 
  listing description generator using the Groq API (LLaMA 3.3 70B)
- Built an interactive map with custom SVG pins, color-coded by listing type, 
  with auto location detection on the Create Post page
- Designed and conducted usability testing across all core features
- Led the final presentation deck

## Tech Stack

- **Frontend:** React 18 + Vite, React Router DOM, React Leaflet, Axios
- **Backend:** Node.js + Express, MongoDB Atlas, Mongoose, JWT, bcryptjs
- **AI:** Groq API (LLaMA 3.3 70B) — chat assistant + listing description generator
- **Image Storage:** Cloudinary
- **Design:** Custom CSS modules, Figma prototyping

## Key Features

- **Explore Map** — Interactive Leaflet map with custom pins, type filters, 
  and keyword search
- **List View** — Card-based listing grid with heart/save toggle
- **Block Assistant** — AI chat bubble powered by Groq for natural language 
  queries about listings
- **AI Listing Writer** — Auto-generates listing descriptions from a title on 
  the Create Post page
- **Messaging** — Two-panel conversation threads with listing context
- **Onboarding** — 5-step guided tour for new users after signup

## Quick Start

```bash
# Clone and install
git clone <repo-url> && cd AIUI_Project
cd server && npm install
cd ../client && npm install --legacy-peer-deps

# Add server/.env
MONGODB_URI=...
JWT_SECRET=...
GROQ_API_KEY=...
PORT=5001

# Run
cd server && npm run dev      # backend on :5001
cd client && npm run dev      # frontend on :5173

# Open
http://localhost:5173
```

## Team

Columbia University — Applied User Interface & AI

## Presentation
[View project slides](The%20Block%20Presentation%20Deck.pdf)

## Demo
[Watch the AI chat assistant in action](https://youtu.be/GV7HH_pIbQU)
