# Smacklebot

Smacklebot is a PC knowledge assistant with a human-in-the-loop review flow. It answers questions strictly from a `KNOWLEDGE_BASE` stored in Cloudflare KV, filters out off-topic questions automatically, and routes unanswered on-topic questions for review via email.

## How It Works

* **Scoped Topic Gate:** Covers PC hardware, builds, troubleshooting, operating systems, software, peripherals, PC culture, and gaming. Off-topic questions are rejected automatically without creating a ticket or using email quota.
* **Verified Knowledge Base:** On-topic questions are answered using only entries in `KNOWLEDGE_BASE`.
* **Human-in-the-Loop Review:** Unanswered on-topic questions generate a ticket in Cloudflare KV and send an email via Resend with **Approve & Add**, **Edit & Approve**, and **Reject** actions.
* **Status Polling & Notifications:** The frontend stores pending ticket IDs in `localStorage` and polls `/status` to notify users when a question is answered or rejected.
* **Bug & Feature Submissions:** Users can submit bug reports or feature requests directly from the header panel via `/feedback`.

## Architecture

* **Frontend (`index.html`):** Hosted on GitHub Pages; provides the chat interface, pending-ticket status banner/notifications, feedback panel, and `README` link.
* **Backend (`worker.js`):** Cloudflare Worker handling `/chat`, `/feedback`, `/approve`, `/edit`, `/reject`, and `/status` backed by the `PC_KB` KV namespace, Gemini API, and Resend API.

## Changelog

* **0.7:** Added bug and feature request submissions, automatic off-topic filtering, `README` link and documentation, and expanded knowledge base entries.
* **0.5:** Created initial Smacklebot Worker and chat interface with human-in-the-loop review and ticket status polling.
