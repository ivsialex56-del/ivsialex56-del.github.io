---
title: YouTube AI Agent
---

# YouTube AI Agent

YouTube AI Agent is a private, single-owner desktop tool that helps the owner run their own two
YouTube channels, **@ivsifilms56** (AI-made short fiction) and **@ivsigames56** (gaming theories and "what if" videos).

## What the app does

- Produces original short videos on the owner's own computer (scripts, AI-generated images,
AI voice-over, music and editing all run locally).
- Uploads finished videos to the owner's own YouTube channels and schedules their publication time
(YouTube Data API v3, `youtube.upload` scope). Every upload is marked as containing synthetic (AI-generated) media.
- Reads the owner's own channel and video statistics (YouTube Data API v3 and YouTube Analytics API,
read-only scopes) so the owner can see what works and improve the next videos.
- Reads public YouTube data (trending videos, public search results) for topic research.

The app is used only by its owner. It is not offered to the public, it does not access anyone
else's channel, and it never deletes or edits existing videos.

## Google user data

The app requests these OAuth scopes, only for the owner's own channels:

| Scope | Why it is needed |
|---|---|
| `https://www.googleapis.com/auth/youtube.readonly` | List the owner's channels and videos, check the status of uploads. |
| `https://www.googleapis.com/auth/yt-analytics.readonly` | Read the owner's channel analytics (views, watch time, retention). |
| `https://www.googleapis.com/auth/youtube.upload` | Upload new videos created by the owner to the owner's channels. |

Read the full [Privacy Policy](privacy.html) and [Terms of Service](terms.html).

**Contact:** [open an issue](https://github.com/ivsialex56-del/ivsialex56-del.github.io/issues)

This app uses YouTube API Services. By using it you agree to the
[YouTube Terms of Service](https://www.youtube.com/t/terms).
