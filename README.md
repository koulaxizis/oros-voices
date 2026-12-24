# orOS voices

Reading voices that [orOS](https://useoros.online) downloads on the person's
device, only when the person asks for them (Settings › Language & search ›
Languages for your texts, or Settings › Accessibility › Read aloud), and
runs there with ONNX Runtime Web. The text read never leaves the device.
Each file is an exact copy of its upstream release, and orOS checks it by
SHA-256 before it keeps it.

Served from GitHub Pages: `https://koulaxizis.github.io/oros-voices/`.
Greek, English and German voices live in
[koulaxizis/oros-models-vision](https://github.com/koulaxizis/oros-models-vision);
this repository keeps the voices of the other languages, so each site stays
under GitHub Pages' 1 GB.

Only voices free for any use are kept: the model card of each voice, and of
the base model it was fine-tuned from, must name a licence without a
non-commercial or no-derivatives condition (CC0, CC BY, public domain,
Apache-2.0, MIT). Voices whose card says "non-commercial", "unknown" or
"see URL" stay out.

| Folder | Language | Voice | Recordings | Fine-tuned from | Licence |
|---|---|---|---|---|---|
| `piper-es-davefx/` | Spanish (Spain) | es_ES-davefx-medium | OHF-Voice voice-datasets, CC0 | rdh (nl_BE, CC0) | CC0 |
| `piper-it-paola/` | Italian | it_IT-paola-medium | OHF-Voice voice-datasets, CC0 | hifi_tts_92 (CC BY 4.0) | CC BY 4.0 |
| `piper-pt-tugao/` | Portuguese (Portugal) | pt_PT-tugão-medium | OHF-Voice voice-datasets, CC0 | hifi_tts_92 (CC BY 4.0) | CC BY 4.0 |
| `piper-ro-mihai/` | Romanian | ro_RO-mihai-medium | OHF-Voice voice-datasets, CC0 | rdh (nl_BE, CC0) | CC0 |
| `piper-fi-harri/` | Finnish | fi_FI-harri-medium | CSS10 Finnish (Harri), CC0 | rdh (nl_BE, CC0) | CC0 |
| `piper-hu-anna/` | Hungarian | hu_HU-anna-medium | OHF-Voice voice-datasets, CC0 | hifi_tts_92 (CC BY 4.0) | CC BY 4.0 |
| `piper-cs-jirka/` | Czech | cs_CZ-jirka-medium | OHF-Voice voice-datasets, CC0 | hifi_tts_92 (CC BY 4.0) | CC BY 4.0 |
| `piper-pl-gosia/` | Polish | pl_PL-gosia-medium | OHF-Voice voice-datasets, CC0 | hifi_tts_92 (CC BY 4.0) | CC BY 4.0 |
| `piper-sq-edon/` | Albanian | sq_AL-edon-medium | folsh.ai (Edon Sekiraqa), CC0 | rdh (nl_BE, CC0) | CC0 |

CC BY 4.0 credit: Hi-Fi Multi-Speaker English TTS Dataset (NVIDIA
Corporation), reader 92 Cori Samuel; Piper voices (rhasspy/piper-voices,
MIT). Each folder's `LICENSE` and the copied model cards have the details.

## How the copies are made

The same tools as oros-models-vision; keep them in step. `sources.json`
lists what to copy. `tools/mirror.py` (Python standard library only)
downloads each file from the pinned upstream commit, checks it against
upstream (Hugging Face LFS files by their SHA-256, small files by their git
blob id) and writes `index.json`. The workflow `.github/workflows/mirror.yml`
runs `tools/test_mirror.py` and the mirror when `sources.json` changes on a
`claude/**` branch and commits the result; on pull requests it only checks
the hashes (`python3 tools/mirror.py --check`).
