# Module 19 — Solutions

## 01 · Forward Process Derivation

By induction: $\mathbf x_1 = \sqrt{\alpha_1}\mathbf x_0 + \sqrt{1-\alpha_1}\boldsymbol\epsilon_1$. Assume $\mathbf x_{t-1} = \sqrt{\bar\alpha_{t-1}}\mathbf x_0 + \sqrt{1-\bar\alpha_{t-1}}\boldsymbol\epsilon$. Then

$\mathbf x_t = \sqrt{\alpha_t}\mathbf x_{t-1} + \sqrt{1-\alpha_t}\boldsymbol\epsilon_t = \sqrt{\bar\alpha_t}\mathbf x_0 + \sqrt{\alpha_t(1-\bar\alpha_{t-1})}\boldsymbol\epsilon + \sqrt{1-\alpha_t}\boldsymbol\epsilon_t$.

The sum of two independent zero-mean Gaussians has variance $\alpha_t - \bar\alpha_t + 1 - \alpha_t = 1 - \bar\alpha_t$, so $\mathbf x_t = \sqrt{\bar\alpha_t}\mathbf x_0 + \sqrt{1-\bar\alpha_t}\boldsymbol\epsilon'$. ∎

**Latent compute:** 512×512×3 = 786,432 values vs. 64×64×4 = 16,384 latents (48× fewer). The denoiser's cost scales with the number of spatial positions (and quadratically in attention layers), so each denoising step is dramatically cheaper.

## 06 · WER (Reference)

```python
import jiwer
ref = open("reference.txt").read(); hyp = open("hypothesis.txt").read()
t = jiwer.Compose([jiwer.ToLowerCase(), jiwer.RemovePunctuation(), jiwer.RemoveMultipleSpaces(), jiwer.Strip()])
print(jiwer.wer(t(ref), t(hyp)))
```

Typical result: `tiny` has a noticeably higher WER than `small`, and `large-v3-turbo` is the best; Spanish WER is usually close to English for clean audio.

## 07 · Podcast Assembly (Reference)

```python
from pydub import AudioSegment
pause = AudioSegment.silent(duration=350)
podcast = AudioSegment.empty()
for i in range(len(lines)):
    podcast += AudioSegment.from_wav(f"line_{i:03d}.wav") + pause
music = AudioSegment.from_file("bg.wav") - 22          # lower the background by 22 dB
podcast = podcast.overlay(music, loop=True)
podcast.export("podcast.mp3", format="mp3", bitrate="128k")
```
