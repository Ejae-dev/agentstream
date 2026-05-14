# AgentStream

A local livestream director for Twitch-style broadcasts. Runs on the operator's
Mac mini, drives OBS Studio for compositing and Twitch output, and exposes a
single control surface (web UI, HTTP API, Twitch chat, local voice) for
switching scenes during a live stream.

See [`stream_prd.md`](./stream_prd.md) for the full product requirements.

## Status

Pre-implementation. Phases are being built incrementally against the PRD,
with CodeRabbit as the quality gate (local CLI pass + GitHub App PR review).

## Stack

- Node 20+, TypeScript strict, ESM
- OBS Studio (driven via OBS WebSocket)
- ffmpeg SRT relays for remote camera feeds
- Whisper (local) for voice + dictation; pluggable remote ASR

## Repo layout

To be filled in as phases land.

## Runbook

To be filled in once Phase 1 is in place.
