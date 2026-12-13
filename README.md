# Home voice commands

Recordings of someone talking to a voice assistant at home in English. Most phrases were recorded on several devices at once. Use it to train or test wake-word and speech-recognition models.

- 6,739 spoken phrases (5.4 hours)
- 27,343 clips (18.3 hours), as most phrases were recorded on several devices

## Quick start

The dataset is on Hugging Face and here on GitHub. The files are the same.

### From Hugging Face

```python
# In a notebook, after: pip install "datasets[audio]"
from datasets import load_dataset
from IPython.display import Audio

ds = load_dataset("domdomegg/home-voice-commands", streaming=True)
clip = next(iter(ds["train"]))

# Show the transcription and display an audio player
print(clip["text"])
Audio(clip["audio"]["array"], rate=clip["sample_rate"])
```

### From GitHub

Download the Parquet files from the [latest release](https://github.com/domdomegg/home-voice-commands/releases/latest): one for `test`, one for `validation` and three for `train`.

```python
# After: pip install pandas pyarrow soundfile
import io
import pandas as pd
import soundfile as sf

df = pd.read_parquet("validation-00000-of-00001.parquet")
row = df.iloc[0]
audio, rate = sf.read(io.BytesIO(row["audio"]["bytes"]))
print(row["text"], rate)
```

To browse the transcriptions without downloading any audio, see [`metadata.csv`](metadata.csv): every column except `audio`.

## Columns

| Column | Description |
|---|---|
| `id` | Clip ID: subset, phrase number, mic number. For example, `guided_000635_06` |
| `audio` | The recording, as mono FLAC (16-bit or 24-bit) |
| `text` | What was said |
| `duration_s` | Length in seconds |
| `sample_rate` | 16000 or 48000 Hz |
| `mic` | The device that recorded it |
| `is_best_mic` | True for one clip per phrase |
| `subset` | `guided` (25,660 clips): phrases read from a screen, including commands, wake words, phrases that sound like the wake word, and spelled-out letters. Labels are the on-screen text, corrected where needed.<br><br>`live` (1,683 clips): real requests to Home Assistant, usually without the wake word. Labels were typed or checked by hand. |
| `split` | `train`, `validation` or `test` |
| `phrase_id` | Shared by all devices' clips of one spoken phrase. Saying the same words again gets a new ID. For example, `guided_000635` |

## Splits

| Split | Phrases | Clips |
|---|---|---|
| `train` | 5,130 | 20,838 |
| `validation` | 693 | 2,773 |
| `test` | 916 | 3,732 |

Full commands only ever appear in one split. Wake words and spelled-out letters can appear in more than one given there's not as many unique combinations of them.

## Mics

| Number | Name | Device | Sample rate |
|---|---|---|---|
| 01 | `vpe1` | Home Assistant Voice PE | 16 kHz |
| 02 | `vpe2` | Home Assistant Voice PE | 16 kHz |
| 03 | `laptop1` | MacBook | 48 kHz |
| 04 | `laptop2` | MacBook | 48 kHz |
| 05 | `laptop3` | Linux laptop | 48 kHz |
| 06 | `phone1` | Google Pixel | 48 kHz (a few clips are 16 kHz) |
| 07 | `phone2` | Samsung Galaxy A40 | 48 kHz |
| 08 | `webcam1` | Logitech Brio | 48 kHz |

We didn't resample the audio, remove noise or change the volume. Some devices are much quieter than others, especially the Voice PEs.

## Notes

- Every label was either prompted or manually validated. In a random audit covering 500 clips, every transcription was exactly correct.
- Numbers are written as words.
- Fillers like "um", "uh" and "ah" are left out. Fillers "like" and "kind of" are kept.
- The main wake word is "Okay Nabu". Some phrases use others, such as "Hey Jarvis" or "Alexa".
- Some clips have some background noise, or start or end mid-sentence (but the `text` transcription is still accurate in these cases).
- Most guided clips from the Voice PEs (`vpe1`, `vpe2`) are very quiet, as they were recorded straight from the microphone, before the device's automatic gain. You may wish to normalise them before listening.

## Versions

| Version | Date | Changes |
|---|---|---|
| 1.0 | December 2026 | First release: 27,343 clips |

To load an exact version from Hugging Face: `load_dataset("domdomegg/home-voice-commands", revision="v1.0")`. On GitHub, each version is a [release](https://github.com/domdomegg/home-voice-commands/releases).

## Licence

[CC BY 4.0](LICENSE)

## Citation

```bibtex
@misc{jones2026homevoicecommands,
  author = {Adam Jones},
  title = {Home voice commands},
  year = {2026},
  publisher = {Hugging Face},
  url = {https://huggingface.co/datasets/domdomegg/home-voice-commands},
}
```
