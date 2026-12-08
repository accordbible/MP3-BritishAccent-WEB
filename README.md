# MP3-BritishAccent-WEB

Verse-by-verse Bible audio dataset in MP3 format with a British English accent for the **World English Bible (WEB)**.

## Dataset Overview

- **Translation:** World English Bible (WEB)
- **Accent / Voice:** British English (`Edwin`)
- **Coverage:** 66 books, 1,189 chapters (31,096 verse MP3 files)
- **Archives:** 71 `.zip` files (~1.98 GB total; each archive is under 99 MB to comply with GitHub file size limits, with longer books split by chapter range)
- **Format:** MP3 (`libmp3lame`, VBR `-qscale:a 2`)

### Directory & File Structure

Extracting all `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/WEB_<book>_<chapter>_<verse>.mp3
```

For example, Genesis 1:1 is stored at:

```text
1_1/WEB_1_1_1.mp3
```

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio.sh)
- **Speech Model:** [`phonon:40m-en`](https://ollama.com/library/phonon) running locally via [Ollama](https://ollama.com/) (voice: `Edwin`)
- **Encoding:** Generated WAV output converted to MP3 using `ffmpeg` (`-codec:a libmp3lame -qscale:a 2`)
- **Source Text:** Plain verse text read from `WEB.bible` (`VersesPlain` table), with markup tags stripped before synthesis

## License

<a href="https://github.com/accordbible/MP3-BritishAccent-WEB">MP3-BritishAccent-WEB</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
