# Story Learning Hub

A lightweight, static web app that turns children's stories into interactive, tablet-friendly English learning hubs. Each story opens as a self-contained HTML page featuring vocabulary cards with speech synthesis, comprehension quizzes, and concept activities.

## Features

- **Single Home Shelf (`index.html`):** Clean grid of large, touch-friendly story cards designed for tablets (iPad) and laptops.
- **Self-Contained Story Hubs:** Each story lives as a single HTML file with built-in audio/speech, quizzes, and activities—no backend or build step required.
- **Zero-Cost Hosting:** Runs natively on GitHub Pages or Cloudflare Pages directly from this repository.

## Project Structure

```text
story-learning-hub/
├── index.html              # Main home/shelf page linking to all stories
├── stories/                # Individual interactive story hubs
│   └── greedy-dog.html
├── assets/                 # Optional images, icons, or thumbnails
└── README.md