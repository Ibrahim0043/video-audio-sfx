# Default Audio & SFX Pipeline for Every Video

For **every** video project (Remotion, HyperFrames, Three.js shorts, `cartoon-3d-short`, `blocky-shorts`, `roblox-shorts`, promos, explainers, screencasts, or any MP4 render), always use the installed **Openverse + Real SFX + Earshot** workflow instead of raw synthesized sound effects (unless the user explicitly asks for synthesized/chiptune audio).

## Mandatory Audio Workflow

1. **Source real recordings via Openverse (`openverse-sfx` skill):**
   - Real SFX only ships 78 CC0 `uisfx` UI sounds. For whooshes, hits, impacts, risers, foley, and ambience, search Openverse (`openverse.org`, no API key required) using:
     `python "C:\Users\Mohammed Ibrahim\.gemini\config\skills\openverse-sfx\scripts\openverse_sfx.py" search "<query>"`
   - **Check every sound's licence before using it:** default to `CC0` / `PDM`. Only use `CC BY` with `--allow-by` and export the attribution from `CREDITS.md` for the video description. Never use `NC`, `ND`, `SA`, or unverified licences.
   - Download verified sounds into `C:\Users\Mohammed Ibrahim\.gemini\antigravity\scratch\sfx-library\openverse` with `--reindex` so `real-sfx` indexes them automatically.

2. **Place SFX on exact frames via Real SFX (`real-sfx` skill):**
   - Load `C:\Users\Mohammed Ibrahim\.gemini\config\skills\real-sfx\SKILL.md`.
   - Extract cues from the project's cue list, HyperFrames composition (`from_hyperframes.py`), screencast (`ui_events.py`), or frames (`find_moments.py`), replace/unbake any placeholder synthesis rather than doubling it, and mix with `mix.py` (`--voice-safe` when narration is present, `--duck` under music).
   - Verify sync, levels, and mono compatibility with `verify.py` and `critique.py`, keeping both the final MP4 and separate SFX WAV track.

3. **Audition, fill gaps, and critique via Earshot (`earshot` MCP + `earshot` / `real-sound` skills):**
   - Audition downloaded or candidate sounds with `earshot` MCP tools (`realness`, `match`, `describe`, `measure`) before final selection.
   - When no suitable Openverse recording is available or custom foley/kits are needed, generate public-domain-learned takes with `earshot` (`make`, `make_set`, `build`, `sfx_render`, `kit_render`).
   - Before delivering any final video, run `earshot` critique/analysis (`critique`, `timeline`, `sheet`, `measure`) on the rendered audio/MP4 and fix sync, masking, clipping, or loudness issues.
