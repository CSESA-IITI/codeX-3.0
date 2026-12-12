# PS2: What Is Your Model Actually Hearing?

**Domain:** AI / ML  
**Dataset:** [SpurAudio](https://huggingface.co/datasets/spuraudioNips/SpurAudio-neurips-anonym)  
**Goal:** Recognise a sound from a few examples, then investigate what happens when its background changes.  
**You need:** Python, NumPy, and the ML ideas from PS0 and PS1. The required work can run on a CPU.

---

## 1. The idea

Imagine showing a model a few examples of a dog barking. Every example also contains rain. Later, you play a dog barking with traffic in the background.

Will the model recognise the bark, or was it relying on the rain?

A **shortcut** is an easy clue that helps on familiar examples but fails when the situation changes. Here, background sounds can become shortcuts.

Your task is to build a simple sound recogniser, compare familiar and changed background conditions, and try to make recognition more reliable.

**You do not need to record audio, mix new clips, or reproduce a research paper.** Use the existing audio mixtures in SpurAudio. You will write your own notebook using the steps below.

## 2. How this dataset works

Each clip contains a **foreground** event, which is the sound to recognise, and a **background** sound mixed with it. Its label names the foreground event.

The official training, validation and test folders contain different foreground classes. Therefore, training an ordinary classifier on `train` and directly predicting the classes in `test` will not work.

Instead, we will use **example-based recognition**:

1. Give the recogniser one labelled example of each of three sounds.
2. Give it other clips with their labels hidden.
3. Predict which labelled example each clip resembles most.

This is called **3-way, 1-shot classification**: three possible classes, with one labelled example per class. You can implement it with feature vectors and distances. No special few-shot learning library is required.

| Term | Meaning in this PS |
|---|---|
| Support clip | A labelled example the recogniser can use |
| Query clip | A clip whose label the recogniser must predict |
| Episode | One small recognition exercise with three support clips and some queries |
| Matched background | A query has the same background category as its class's support clip |
| Changed background | A query has a different background category from its class's support clip |

## 3. Set up and download

Use Google Colab or a local Jupyter notebook. A GPU is optional.

In a notebook cell, install:

```python
%pip install numpy pandas matplotlib scikit-learn librosa soundfile huggingface_hub
```

For the required work, download only `validation` and `test`. The larger `train` folder is needed only for the optional CNN extension.

```python
from pathlib import Path
from huggingface_hub import HfApi, snapshot_download

repo = "spuraudioNips/SpurAudio-neurips-anonym"
revision = HfApi().dataset_info(repo).sha
snapshot_download(
    repo_id=repo,
    repo_type="dataset",
    revision=revision,
    allow_patterns=["validation/**", "test/**"],
    local_dir="spuraudio",
)
root = Path("spuraudio")
print("Dataset revision:", revision)
```

Keep the revision in your submission so someone else can use the same dataset version.

Each downloaded split has an `audio` directory and a `metadata.csv` file. The CSV contains:

| Column | Meaning |
|---|---|
| `file_name` | Audio path relative to that split's directory |
| `label` | Foreground class |

For example, the full path to a validation clip is `root / "validation" / row["file_name"]`.

**First checkpoint:** read the CSV with pandas, print its first five rows, count clips per label, and play a few recordings with `IPython.display.Audio`. Do not begin modelling until you can load and listen to a clip.

### Finding the background category

In this release, filenames encode the foreground, background and mixture settings. Read the foreground from the CSV's `label`; extract the background from the filename:

```python
def background_name(file_name, label):
    name = Path(file_name).name
    prefix = label + "-"
    if not name.startswith(prefix) or "_alpha=" not in name:
        raise ValueError(f"Unexpected filename: {name}")
    return name[len(prefix):].split("_alpha=", 1)[0]
```

For a hypothetical filename `cat-rain_alpha=0.1_loop=1_id=3.wav`, the foreground is `cat` and the background is `rain`.

Create a `background` column and print a table of counts for every `(label, background)` pair. Some groups are small, so check counts before sampling.

**Use filenames and background names only to organise the experiment. The recogniser must receive audio features, not filenames, background names, or query labels.**

## 4. Task A: Build a simple recogniser

### Step 1: Turn audio into numbers

An audio waveform is a sequence of amplitudes. A **spectrogram** describes how its frequency content changes over time. Plot one waveform and one log-mel spectrogram, and explain their axes.

For the baseline recogniser, extract **MFCCs**. These describe the spectral shape of short portions of audio. You can use `librosa.feature.mfcc`; you do not need to derive the mathematics.

Use these starting settings consistently:

| Setting | Baseline |
|---|---|
| Sample rate | 16,000 Hz |
| Channels | Mono |
| MFCC coefficients | 20 |
| FFT size | 512 |
| Hop length | 160 samples |
| Feature vector | Mean of each MFCC coefficient over time |

Load with `librosa.load(path, sr=16000, mono=True)`. Skip empty or unreadable files and report how many you skipped. Use the full available clip; taking a mean gives a fixed-size vector even when durations differ.

The MFCC output has shape `(20, number_of_frames)`. Taking the mean over the time axis gives **20 numbers per clip**. Cache these vectors so you do not recompute them in every episode.

### Step 2: Predict by similarity

For each query, calculate its Euclidean distance from each of the three support vectors. Predict the label of the nearest support vector.

For example, if the distances to the cat, cow and frog examples are 8, 3 and 6, predict **cow**.

That is your baseline model. It has no gradient-descent training stage: its labelled support examples determine its predictions. This connects to the distance-based ideas you used in clustering.

## 5. Task B: Change the backgrounds

Use the **validation split** while writing, debugging and improving your pipeline. Follow this sampling procedure.

### Build one episode

1. Find classes with at least two background categories that each have at least **two usable clips**.
2. Randomly choose three eligible classes.
3. For each class, choose two eligible backgrounds, called **A** and **B**. Make the three classes' A backgrounds different from one another; resample the choices if necessary.
4. From background A, sample **two different clips**. Use one as support and the other as the matched query.
5. From background B, sample **one clip** as the changed-background query.

You now have **three support clips, three matched queries and three changed-background queries**. The same three support clips must be used for both query conditions. Within an episode, no file may appear in more than one role.

Example layout below is illustrative; choose combinations that actually exist in the metadata.

| Class | Support background | Matched query background | Changed query background |
|---|---|---|---|
| Sound 1 | Rain | Rain | Wind |
| Sound 2 | Keyboard | Keyboard | Rain |
| Sound 3 | Traffic | Traffic | Keyboard |

Predict all six query labels. Query labels are available to your evaluation code for scoring, but must never enter the prediction function.

### Repeat the experiment

One episode has very few queries, so its score is noisy. Generate **30 episodes with random seed 42**, using sorted file lists before sampling, and average the results. Files may be reused across episodes. Save the selected paths and roles in `validation_episodes.csv` so every method uses exactly the same episodes.

If a sampling attempt cannot meet the rules, retry with other choices. If the split cannot produce any eligible three-class episode, print the count table and explain the issue; do not silently reuse a support clip as a query.

Calculate:

- **Matched accuracy:** correct matched-query predictions divided by all matched queries.
- **Changed accuracy:** correct changed-query predictions divided by all changed queries.
- **Gap:** matched accuracy minus changed accuracy, in percentage points.

For example, 70% matched accuracy and 45% changed accuracy give a gap of **25 percentage points**. Random guessing among three classes scores about 33.3% on average.

Do not assume the gap must be large or positive. Report what you observe.

**Interpretation matters:** these are different query recordings, not the identical foreground recording with only its background replaced. A gap indicates sensitivity under this sampling procedure; it does not, by itself, prove the model ignored the foreground. Inspect examples and discuss other possible explanations. This is a simplified classroom experiment, not a reproduction of the paper's benchmark.

## 6. Task C: Try to improve it

Keep the baseline and try **two changes**, first one at a time. Pick manageable changes such as:

| Change | What to investigate |
|---|---|
| Add MFCC standard deviations | Does variation over time contain useful information lost by the mean? |
| Use cosine distance | Does comparing vector direction work better than Euclidean distance? |
| Add delta-MFCC summaries | Does the way the sound changes over time help? |
| Apply a simple audio filter | Does reducing some frequencies help the foreground, or damage it? |

Explain your hypothesis before each experiment. Use the same processing for support and query clips. If you learn a scaler, PCA transform or another data-dependent preprocessing step, fit it on development data only and freeze it before final testing.

Choose your final method using validation results. Aim for better changed-background accuracy while keeping useful matched-background performance. A small gap is not an achievement if both scores are near random guessing.

An unsuccessful idea is still worth reporting. You are not required to make every change improve the score.

### Optional extension: Learn audio features with a CNN

If you want a neural-network challenge, download the official `train` split and train a small CNN on log-mel spectrograms to predict its foreground labels. Replace the final classification layer with the network's feature vector, then use nearest-support matching on validation and test episodes.

The CNN learns its weights only from `train`; validation is for selecting settings. The unseen classes are recognised through their support examples. Reuse your PS1 knowledge, but keep this extension small. It is **not required** to complete PS2.

## 7. Final evaluation

Once your methods and settings are fixed:

1. Build 30 episodes from the official **test** split using the same rules and random seed **2026**.
2. Save them as `test_episodes.csv` and reuse them for all methods.
3. Evaluate the baseline, each individual change, and your chosen final method.
4. Report all results. Do not select new settings after seeing test scores.

Using the labelled support clips inside test episodes is intentional: they are the examples the recogniser is allowed to use. The query labels are only for scoring.

| Method | Matched accuracy (%) | Changed accuracy (%) | Gap (percentage points) |
|---|---:|---:|---:|
| Baseline: MFCC mean + Euclidean distance | | | |
| Change 1 | | | |
| Change 2 | | | |
| Final method, chosen on validation | | | |

If your final method is identical to one of the individual changes, say so; you do not need an extra experiment just to fill a row.

These episodes reuse a small pool of recordings. Treat the results as a classroom comparison, not as 30 independent datasets. The published CSVs also do not provide original source-recording IDs, so distinct mixture filenames alone do not establish independence of their underlying sources. Mention this limitation.

## 8. What to submit

Submit a GitHub repository containing:

- **A runnable notebook or Python scripts:** download, inspect, extract features, sample episodes, predict and evaluate. Include dependency installation and instructions to run from a fresh environment.
- **A short report:** your approach, feature settings, validation experiments, final test results table, and conclusions. Around 1-2 pages is enough.
- **Visual evidence:** one waveform, one log-mel spectrogram, an accuracy comparison plot, and a confusion matrix for the final method's changed-background queries.
- **Three inspected query examples:** include the true label, prediction, support/query backgrounds, and a short explanation based on listening. Include mistakes when available.
- **Reproducibility files:** dataset revision, random seeds, episode CSVs and query predictions. In prediction logs, include the episode, query path, condition, true label and predicted label.

Do not upload the dataset to your GitHub repository. Save or download your work before ending a Colab session.

Answer these questions in your report:

1. What audio information did your feature vector retain, and what did it discard?
2. What changed between matched and changed-background evaluation?
3. What evidence suggests background sensitivity? What does that evidence fail to establish?
4. Which change helped most, and which did not help? Why might that have happened?
5. If your model were used in a new room, what would you test before trusting it?

**A clear, reproducible investigation with honest results is the goal. There is no required accuracy target and no requirement to reproduce a dramatic failure.**

## 9. Resources

- [SpurAudio dataset and downloads](https://huggingface.co/datasets/spuraudioNips/SpurAudio-neurips-anonym)
- [Original SpurAudio paper](https://arxiv.org/abs/2605.13672) - optional background reading; reproducing its methods is not required.
- [Downloading files with huggingface_hub](https://huggingface.co/docs/huggingface_hub/guides/download)
- [librosa documentation](https://librosa.org/doc/latest/index.html) - search for `load`, `feature.mfcc`, `feature.melspectrogram`, `feature.delta` and `display.specshow`.
- [scikit-learn documentation](https://scikit-learn.org/stable/) - search for pairwise distances and confusion matrices.

If you get stuck, work in this order: **load one clip, extract one vector, predict one query, complete one episode, then repeat it.**
