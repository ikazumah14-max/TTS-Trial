# TTS Trial

Public repo for TTS trials with EdgeTTS via GitHub Actions.

- Workflow: `.github/workflows/tts-trial.yml` (manual `workflow_dispatch` only)
- Input: `script/trial.txt`, voice `ja-JP-NanamiNeural` by default
- Output: MP3 uploaded as a GitHub Actions artifact only (retention 1 day)
- No audio is pushed or committed to this repo, and no release is made.
- Public repo, so standard GitHub-hosted Actions runners are free / unlimited for minutes; the 6-hour per-job limit still applies.

To try it: Actions → "TTS trial (EdgeTTS, artifact only)" → Run workflow → download the `tts-trial` artifact.
