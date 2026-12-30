<img src="pages-guide/icon.svg" width="64" height="64" alt="SongAnalyzer waveform emblem">

# SongAnalyzer

Explore how the mood of a recording compares with the mood suggested by its lyrics.

**[Open the listening guide on GitHub Pages](https://roni-altshuler.github.io/SongAnalyzer/)**

The **static guide** explains waveform levels, mood estimates and what a close match means. You cannot upload audio or lyrics, run analysis, identify tracks, sign in, view history or Mood Atlas, or share readings there.

**Existing share and revoke links** belong to the original application. Never forward them to Pages. The host may log the address you request. An unavailable link does not establish that a reading is private, revoked or deleted.

## Run the research app locally

The separate Next.js app uses React, TypeScript and Tailwind CSS. Use Node.js 24 LTS and npm. Local audio measurements and keyword analysis work without provider keys.

```bash
git clone https://github.com/roni-altshuler/SongAnalyzer.git
cd SongAnalyzer
npm ci
npm run dev
```

Open `http://localhost:3000/analyze`. Use only material you own or have permission to analyze. For a first test, leave integrations unconfigured and use original material that contains no private information. Next.js may need network access to load fonts.

### What the measurements mean

- **Audio.** Choose a local recording and select a passage in the WaveSurfer player. Peak and root mean square (RMS) measure digital signal level in dBFS. They do not measure perceived loudness or locate verses. Web Audio and a worker using Meyda provide signal features, with a simpler fallback. Tempo, key and mood estimates apply to the whole clip. Silence or a weak signal can produce unreliable estimates.
- **Text.** Keyword rules supply themes and a fallback mood. With Hugging Face configured, an English emotion classifier can supply the dominant mood and sentiment. The default confidence score then weights the classifier at 70% and the keyword score at 30%. This score is uncalibrated.
- **Comparison.** The app maps the two readings onto valence (negative to positive) and arousal (calm to energetic). Nearby points suggest similar estimated moods. Missing coordinates leave the comparison unavailable. A close match cannot prove song identity, artistic intent or commercial potential. There is no validated hit predictor.

The [key estimator](lib/audio/key.ts) uses the Krumhansl–Schmuckler method to compare the clip’s pitch distribution with 24 major and minor profiles from Krumhansl and Kessler (1982). The [fingerprinting code](lib/fingerprint/constellation.ts) pairs spectral peaks following Avery Wang’s *An Industrial-Strength Audio Search Algorithm* (2003).

See [listening windows](docs/LISTENING_WINDOWS.md), [comparison evidence](docs/COMPARISON_EVIDENCE.md) and the [scoring code](lib/analysis/blend.ts).

## Data sources and privacy

**Local audio analysis** stays in the browser session. Remote preview analysis, new fingerprint indexing and saving audio-derived readings are disabled. Identification at `/identify` is separate. It sends browser-computed fingerprint hashes to a configured, licensed catalog. The optional AudD fallback sends a clip only after explicit confirmation and may incur provider charges.

**Text analysis** sends submitted text to the app server. Optional Hugging Face inference may send text for Helsinki-NLP translation and emotion classification using `j-hartmann/emotion-english-distilroberta-base` or `bhadresh-savani/distilbert-base-uncased-emotion`. See the [analysis route](app/api/analyze/route.ts) and [model selection](lib/analysis/transformer.ts).

**History and sharing.** The app can keep up to 20 previews in browser storage, each with up to 120 characters of submitted text. It also [attempts a server save](app/analyze/page.tsx) with up to 500 characters and any selected track metadata, even if you never choose Share. With Supabase configured, that can preserve a short input in full. A [sharing error](lib/db/analyses.ts) can leave a reading public because publication and the share metadata write are separate steps. Keep sensitive text out of the app and verify access before enabling sharing.

**Mood Atlas** summarizes public and seeded readings when the database is configured. Synthetic examples can appear in the same charts as public readings, so the charts cannot establish trends across music as a whole.

**Track discovery** at `/discover` offers metadata and listening links. Spotify search requires credentials and may be rate-limited. Genius supplies metadata only. MusicBrainz and AcousticBrainz enrichment depends on availability. The app does not fetch lyrics from these providers. See [track exploration](docs/TRACK_EXPLORATION.md), [artist identities](docs/ARTIST_PROFILES.md) and [Spotify asset attribution](public/brands/README.md).

For optional integrations, review [.env.example](.env.example) and the relevant provider terms first. Keep secrets in an untracked `.env.local` and service-role credentials on the server.

## Verification

```bash
npm run lint
npm run typecheck
npm test
npx playwright install chromium
npm run test:e2e
```

Stop the development server before the browser tests so Playwright can start its own. The [CI workflow](.github/workflows/ci.yml) runs these checks on pull requests. The Supabase row-level security suite is skipped unless `SUPABASE_LOCAL=1` and requires a separate local test database. These tests check software behavior. They do not establish model accuracy or verify a live service.

GitHub Pages publishes only the [static guide files](pages-guide/) through a [manual release workflow](.github/workflows/pages-guide.yml). Changing this README does not republish the guide.

More project notes cover [track navigation](docs/TRACK_NAVIGATION.md), [lyrics entry](docs/TRACK_HANDOFF.md), [themes and accessibility](docs/CROSS_PAGE_THEME.md) and [other verification work](docs/).

## Author

Roni Altshuler
