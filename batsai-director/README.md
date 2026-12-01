# BATSAI AI DIRECTOR — v0.1

Open `index.html` in current desktop Chrome or Edge. No install or API key is required. Download the file using GitHub's raw/download control; opening GitHub's source viewer is not the application.

## Current features
- Editable six-beat directing framework, shot timing, camera and actor direction, character continuity, target model labels and English prompts.
- JSON project import/export (brief and prompts only; media and timeline are not persisted).
- Local video import, reordering, trimming and sequential preview.
- 720p WebM real-time rendering with optional music replacing source audio. Browser support varies; keep tab visible. Output may have small gaps while loading clips and is not frame-accurate.

## Production roadmap
1. Server-side LLM director: structured scene scripts, shot actions, continuity bible, revisions, validation and language localization.
2. Authorized provider adapters for video generation, reference images, async jobs, cancellation, cost limits and explicit billing mode. Never expose API keys in the browser or commit them. Verify provider capabilities and unlimited eligibility before submitting any job.
3. Persistent assets, nondestructive timeline, precise FFmpeg MP4 rendering, original audio mixing, subtitles, transitions and color grading.
4. QA: shot continuity, timing, visual artifacts, audio levels, tests, and deployment.

This is a template-based local prototype, not a fully autonomous AI director. No external generation, paid jobs, or deployment is configured. Browser behavior needs manual testing. Repository is public: do not add confidential project details or credentials.
