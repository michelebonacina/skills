# tube-and-tell

Retrieves existing YouTube captions so an agent can provide a transcript, quote a timestamped excerpt, or answer questions about what is said. The skill prefers manually created captions in the selected language and falls back to automatically generated captions when available. It labels the source and does not pretend that captions reveal the video's visuals.

## Usage

Give the agent a YouTube URL, your requested language if it matters, and what you want to know. If the language is unclear, the agent may list available tracks and ask you to choose.

The preferred method uses the [`youtube-transcript-api`](https://github.com/jdepoix/youtube-transcript-api) CLI. If it is not already installed, the agent can use `uvx` with your permission; this may download Python and packages into a cache. If available, [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) is an alternative for extracting subtitles. Neither method requires an API key for accessible captions, but both depend on YouTube and can fail.

The skill asks before using credentials, paid services, downloading audio, or uploading it to a third party. Captions may be unavailable, inaccurate, or blocked; in that case the agent explains the problem instead of inventing a transcript. Speech-to-text is an optional alternative, not a built-in feature of this skill.

## Example prompts

```text
Use tube-and-tell to give me the first two sentences of this video: https://www.youtube.com/watch?v=Jesl78tutnY
```

```text
Summarize this YouTube video in English and include timestamps for its main points: <URL>
```

```text
Find the part of <URL> where the speaker discusses testing, and quote the relevant captions with timestamps.
```

```text
List the available caption languages for <URL> and fetch the Italian captions if available.
```

In Pi, you can also explicitly invoke the skill with `/skill:tube-and-tell <URL>`. If you just installed it, reload or restart Pi so it can discover the skill.

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
