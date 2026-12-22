<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/title_dark.png">
    <img src="./docs/readme/title_light.png" width="400" alt="Fision">
  </picture>
  <p><b>The magic starts with the fision of your music.</b></p>
  <p>
    <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
    <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
    <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
    <img src="https://img.shields.io/badge/CUDA-76B900?logo=nvidia&logoColor=white" alt="CUDA">
    <a href="https://github.com/jotapemj/Fision-AppAndroid"><img src="https://img.shields.io/badge/App-Android-34A853?logo=android&logoColor=white" alt="App: Android"></a>
    <a href="https://github.com/jotapemj/Fision-AppWeb"><img src="https://img.shields.io/badge/App-Web-4285F4?logo=googlechrome&logoColor=white" alt="App: Web"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-BD0000" alt="License: AGPL-3.0"></a>
  </p>
</div>

FisionServer is the self-hosted backend of Fision. A song sent from the
Fision app, for [Android](https://github.com/jotapemj/Fision-AppAndroid) or
the [web](https://github.com/jotapemj/Fision-AppWeb), comes back as
separate stems with beats, chords, metronomes and lyrics, all processed on
the server's own GPU. Accounts, library and models stay on the host that runs
it.

## What it does

* **Stem separation**: vocals, lead and backing vocals, bass, drums or the
  full kit split into pieces, guitar, piano, trombone, strings and winds.
* **Beats and downbeats**, with the time signature detected.
* **Chords** synchronized to the beat, in MusGlyphs notation.
* **Metronomes** at half, normal and double speed.
* **Synced lyrics** on demand, word by word, in 99 languages.
* **Cover art and tags** read from the original file.

## Also

* **Multi-user**: each account has its own library, playlists and avatar.
* **Processed once**: a song already in the library downloads again without
  reprocessing.
* **Safe reprocessing**: a failed or cancelled job never destroys the
  previous result.
* **Shared GPU queue** that waits for free VRAM and survives restarts.
* **Web app** served by the server itself at `/app/`.
* **Admin panel** in the browser, in 10 languages.
* **Command line** to run the pipeline without the server.

## Getting started

1. Start the server with Docker on a Linux machine with an NVIDIA GPU (see
   [Install](#install)). AMD GPUs are supported experimentally, and it also
   runs on the CPU, much slower.
2. Check the installation and download every model up front (several GB),
   plus the demo song that new accounts receive:

   ```bash
   docker compose exec fision python -m fision_server.doctor
   docker compose exec fision python -m fision_server.prefetch
   ```

3. Create the first account, which becomes the administrator. Every new
   account starts with the demo song in its library:

   ```bash
   docker compose exec fision python -m fision_server.useradd <name>
   ```

4. Install the [Fision app](https://github.com/jotapemj/Fision-AppAndroid) and
   sign in with the server address and the account. Or open the web app at
   `/app/` on the server. The web app needs HTTPS, which `tailscale serve`
   provides, or `localhost` on the server itself; over plain HTTP on the
   local network the browser blocks its audio engine (see
   [Reverse proxy and HTTPS](docs/REFERENCE.md#reverse-proxy-and-https)).

On a [native install](#native-install) the same commands run without the
`docker compose exec fision` prefix, and `python -m fision_server.run`
starts the server.

> [!WARNING]
> The server speaks plain HTTP. Reach it through
> [Tailscale](https://tailscale.com) or the local network, never directly
> from the internet.

The [server reference](docs/REFERENCE.md) covers configuration, the
HTTP API, the admin panel and deployment as a systemd service. When
something does not work, `python -m fision_server.doctor` is the first step:
it names the problem and the fix.

## How it works

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/readme/architecture-dark.svg">
    <img src="./docs/readme/architecture-light.svg" width="860" alt="Fision architecture: the client app uploads audio over HTTP to FisionServer, which runs the pipeline as an isolated GPU process, one job at a time; the results go to the per-user library and the app downloads them as a zip.">
  </picture>
</div>

* **Server** (`fision_server/`): accounts, job queue and the per-user
  library, where each song is stored under the hash of its audio.
* **Pipeline** (`fision/`): the audio work, run as an isolated
  process per job. The server and the CLI call the same pipeline.

<details>
<summary><b>The pipeline in detail</b></summary>

**Stem separation** runs a fixed model chain on the GPU through
`audio-separator`: a RoFormer splits vocals and instrumental, HTDemucs `ft`
gives bass and drums, HTDemucs `6s` gives guitar and piano, an MDX23C drum
separator can split the kit, BS-RoFormers trained for trombone and for bowed
strings give those instruments, and a wind model pulls the remaining brass and
woodwinds from what is left. `other` is always derived by subtraction.

**Beats and downbeats** come from beat_this (ISMIR 2024), on the CPU and in
parallel with the separation. The frame-level logits of the three published
checkpoints are averaged and decoded by madmom's Dynamic Bayesian Network,
which tracks beats and downbeats jointly. The time signature is detected
between 3/4 and 4/4, from 55 to 215 BPM.

**Chords** come from BTC, a Transformer with a 170-chord vocabulary, included
as a git submodule. BTC labels frames of about 0.09 s without knowing the
beat, so dense mixes flicker between a chord and its seventh (`C`, `C7`,
`C`). Fision synchronizes the result to the beats:

1. Frame probabilities are averaged within each beat.
2. A Viterbi pass over the beats picks the most likely sequence, with a cost
   for every change. Changes are cheaper on the downbeat and at half-bar,
   and much cheaper within a chord family (same root and triad: `C`, `C7`,
   `Cmaj7`, `C6`).
3. Consecutive chords of the same family are merged and labeled with the
   member that accumulates the most probability.

Chords therefore change only on beats. The `FISION_CHORDS_*` variables set
the strength, and `FISION_CHORDS_SMOOTH=0` restores the raw BTC output.

**Lyrics** are opt-in and outside the main pipeline. Whisper (through
`faster-whisper`) transcribes the isolated vocals with word timestamps, and
the result is split into lines for karaoke. The model is loaded per request,
so it does not hold VRAM between jobs.

</details>

## Install

Docker is the recommended way: the image carries the validated Python,
PyTorch and GPU stack, so the host only needs the GPU driver. The native
install suits development and machines without Docker.

| GPU | Docker | PyTorch index (native) |
|---|---|---|
| NVIDIA RTX 20xx and newer | `compose.yaml` (published image) | `cu129` |
| NVIDIA GTX 9xx, 10xx, V100 | `FISION_IMAGE_TAG=cu126` | `cu126` |
| AMD RX 6800/6900, RX 7000, RX 9000 (experimental) | `compose.rocm.yaml`, built locally; see [AMD GPUs](#amd-gpus-experimental) | `rocm7.2` |
| None | `compose.cpu.yaml` | `cpu` |

### Docker

Requirements:

* Linux with the NVIDIA driver (575 or newer for `cu129`).
* [Docker Engine](https://docs.docker.com/engine/install/) with Compose 2.24 or
  newer (`docker compose version`).
* [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html),
  registered with `sudo nvidia-ctk runtime configure --runtime=docker`.
  Not needed for AMD cards, which have their own steps in
  [AMD GPUs](#amd-gpus-experimental).
* Disk: about 15 GB for the image (4 GB without a GPU), 6 GB for the model
  weights, and room for the library. Docker keeps images under
  `/var/lib/docker`, on the system disk; `data-root` in
  `/etc/docker/daemon.json` moves them elsewhere.

```bash
git clone https://github.com/jotapemj/Fision-Server.git
cd Fision-Server
cp .env.example .env               # adjust if needed
mkdir -p data library models
docker compose up -d
```

The server listens on `127.0.0.1:8000`. Docker publishes ports past host
firewalls such as UFW, so the default stays on loopback; `FISION_BIND` in
`.env` sets the address, for example the one from `tailscale ip -4`. Logs go
to `docker compose logs fision`, in UTC unless `TZ` is set.

Accounts, library and model weights live in host folders, which survive any
update of the image. By default they are `data`, `library` and `models` next
to `compose.yaml`; `FISION_DATA_PATH`, `FISION_LIBRARY_PATH` and
`FISION_MODELS_PATH` in `.env` move them, for example to another disk.
Relative paths are resolved from the folder that holds `compose.yaml`.
Inside the container they always appear as `/data`, `/library` and
`/models`; the admin panel and `doctor` show both sides.

> [!IMPORTANT]
> Create the folders before the first start, as above. The container runs as
> UID 1000, and a folder Docker creates on its own belongs to root. If the
> server reports that it cannot write to a folder, give it to that user:
> `sudo chown -R 1000:1000 <folder>`.

Images are published for each GPU generation (see
[Choosing the PyTorch index](#choosing-the-pytorch-index)), selected with
`FISION_IMAGE_TAG`:

* `cu129` (also `latest`): Turing and newer.
* `cu126`: Maxwell, Pascal and Volta.
* `cpu`: no NVIDIA GPU, started with
  `docker compose -f compose.yaml -f compose.cpu.yaml up -d`.

AMD cards have no published image; see [AMD GPUs](#amd-gpus-experimental).

Each release is also tagged with its version, such as `2.0.0-cu129`.

To update:

```bash
git pull
docker compose pull
docker compose up -d
```

Installations from before 2.1.0 have no demo song for new accounts until
`docker compose exec fision python -m fision_server.prefetch` is run once.

After editing `.env`, apply it with `docker compose up -d`. `docker compose
restart` keeps the old values.

If `docker compose up` fails with `could not select device driver "nvidia"`,
the NVIDIA Container Toolkit is missing or not registered with Docker. Without
a GPU, use `compose.cpu.yaml` as shown above.

To build the image locally instead, clone with `--recurse-submodules` (the
BTC weights are needed) and run `docker compose build`. A build downloads
several GB and needs about 40 GB of free disk; `docker builder prune`
frees the build cache afterwards.

### AMD GPUs (experimental)

AMD cards run through ROCm, on Linux only. Compose builds the image from the
repository, so the clone needs `--recurse-submodules`. The host needs the
`amdgpu` kernel driver, which mainstream distributions ship; ROCm itself
comes inside the image.

* Supported architectures: RX 6800 and 6900 (`gfx1030`), RX 7000
  (`gfx1100` to `gfx1102`) and RX 9000 (`gfx1200`, `gfx1201`). Other RX 6000
  cards may work with `HSA_OVERRIDE_GFX_VERSION=10.3.0` in `.env`.
* Lyrics always run on the CPU: Whisper's engine has no ROCm build.
* Not tested on real AMD hardware yet. Reports are welcome as issues.

> [!WARNING]
> The ROCm image is large: about 25 GB, against 14 GB for the NVIDIA one,
> because PyTorch for ROCm ships its GPU libraries for every supported
> architecture. The first build downloads about 7 GB and needs around 60 GB
> of free disk for the build cache. `docker builder prune` frees that space,
> but the next update then rebuilds the image from scratch.

```bash
git clone --recurse-submodules https://github.com/jotapemj/Fision-Server.git
cd Fision-Server
cp .env.example .env
echo "FISION_RENDER_GID=$(getent group render | cut -d: -f3)" >> .env
mkdir -p data library models
docker compose -f compose.yaml -f compose.rocm.yaml up -d
```

The first `up` builds the image (it downloads about 7 GB). To update,
`git pull` and run the same `up` again; it rebuilds only what changed.
`doctor` reports the card, the ROCm version and whether its architecture is
supported.

### Native install

```bash
# 1. Clone WITH submodules (BTC lives as a submodule, weights included)
git clone --recurse-submodules https://github.com/jotapemj/Fision-Server.git
cd Fision-Server
# (if cloned without --recurse-submodules)
git submodule update --init --recursive

# 2. System deps (not pip): audio and the compiler madmom needs
sudo apt install ffmpeg build-essential python3.12-dev

# 3. Python 3.12 virtual environment
python3.12 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate

# 4. PyTorch FIRST, from the index for the GPU (see below)
pip install torch==2.13.0 torchaudio==2.11.0 torchvision==0.28.0 --index-url https://download.pytorch.org/whl/cu129

# 5. Everything else, at the validated versions
pip install -r requirements.txt -c constraints.txt
```

After `git pull`, run `python -m fision_server.prefetch` again: each server
version pins its own web app, which a native install downloads.

### Choosing the PyTorch index

The index depends on the GPU generation and the NVIDIA driver. All of them
use CUDA 12, the version faster-whisper (lyrics) is built for, so PyTorch
and Whisper share one set of CUDA libraries.

* **`cu129`**: Turing and newer (RTX 20xx to 50xx), driver 575 or newer.
  This is the validated configuration.
* **`cu126`**: Maxwell, Pascal and Volta (GTX 9xx, GTX 10xx, V100), driver
  560 or newer. Not tested on real hardware.
* **`cpu`**: no GPU. Much slower.
* **`rocm7.2`**: AMD cards, experimental (see
  [AMD GPUs](#amd-gpus-experimental)). The user running the server must be in
  the `render` and `video` groups.

Check the driver with `nvidia-smi` and the result with
`python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_arch_list())"`.
`torchaudio` stays at 2.11.0: no newer release exists, and only `beat_this`
uses it.

> [!NOTE]
> On Pascal and older cards, set `FISION_WHISPER_COMPUTE=int8` and
> `FISION_SEP_AUTOCAST=0`. These GPUs have no fast fp16: Whisper would fall
> back to fp32, and the separator runs slower with autocast.

`requirements.txt` lists the direct dependencies and `constraints.txt` pins
everything else to the validated stack, so two installs made months apart
get the same versions. Do not add `nvidia-*` packages by hand: PyTorch
brings the CUDA libraries.

### Model weights

The separation models, the Whisper checkpoint and the `beat_this`
checkpoints download automatically on first use. The BTC weights ship inside
the submodule, so a recursive clone already has them.

`FISION_MODELS_DIR` keeps all weights under a single root:

* `separator/`: `audio-separator` models. Overridden by
  `FISION_SEP_MODEL_DIR`.
* `hf/`: Whisper. Overridden by `HF_HOME`.
* `torch/`: `beat_this` checkpoints. Overridden by `TORCH_HOME`.

Without it, each library keeps its usual default under `~/.cache`.

> [!NOTE]
> Separation weights take several GB. Keep them on a persistent disk, never
> on a RAM-backed `/tmp`.

## Without the server

The pipeline also runs on its own, for quick tests or a single song.

**Command line.** Runs the pipeline on one file. By default it writes to a
plain folder; `--save-server` stores the result in the library instead
(`FISION_LIBRARY`, owner `FISION_LOCAL_USER`). Run it from the repository
root, with the virtual environment active.

```bash
python -m fision <input_audio> <output_dir> [config.json] [--device cpu|cuda]
python -m fision <input_audio> [config.json] --save-server   # into the library
```

**Lyrics.** Once a song has a `vocals.flac`, the same transcription the
server uses writes `lyrics.json` into `<output_dir>`. `language` is an ISO
code (`en`, `es`, `fr`...); omit it or pass `auto` to detect it.

```bash
python -m fision.lyrics_cli <vocals.flac> <output_dir> [language]
```

## Credits

Fision builds on these projects. Each keeps its own license; check upstream
before redistributing.

**Separation and analysis**

- [audio-separator](https://github.com/nomadkaraoke/python-audio-separator):
  RoFormer, Demucs and MDX models. MIT. The model weights are downloaded on
  first use (or with `prefetch`) and keep the licenses set by their authors.
- [BS-RoFormer Trombone](https://huggingface.co/Jotapemj/bs-roformer-trombone):
  the trombone model, fine-tuned from the viperx BS-RoFormer with
  [Music-Source-Separation-Training](https://github.com/ZFTurbo/Music-Source-Separation-Training).
  MIT.
- [BS-RoFormer Strings](https://huggingface.co/Jotapemj/bs-roformer-strings):
  the bowed-strings model (violin, viola, cello, double bass, sections),
  fine-tuned the same way. MIT.
- [beat_this](https://github.com/CPJKU/beat_this), Foscarin, Schlüter and
  Widmer (CPJKU, ISMIR 2024): beats and downbeats. MIT. Its checkpoints are
  downloaded from CPJKU on first use.
- [madmom](https://github.com/CPJKU/madmom), CPJKU / OFAI: Dynamic Bayesian
  Network tracker. Source code BSD 2-Clause. The model files bundled with
  madmom (CC BY-NC-SA 4.0) are not used by Fision.
- [BTC](https://github.com/jayg996/BTC-ISMIR19), Jonggwon Park et al., *A
  Bi-Directional Transformer for Musical Chord Recognition* (ISMIR 2019):
  chords, through a compatibility fork. MIT.
- [Whisper](https://github.com/openai/whisper), OpenAI, through
  [faster-whisper](https://github.com/SYSTRAN/faster-whisper): lyrics. MIT.

**Demo song**

- "Airplane Mode" by [Josh Woodward](https://www.joshwoodward.com/song/AirplaneMode),
  licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  Fision distributes it separated into stems, with its analysis files and
  synchronized lyrics. Downloaded by `prefetch`; not part of the repository.

**Web app**

- [Fision-AppWeb](https://github.com/jotapemj/Fision-AppWeb): the web client,
  a separate project under GPL-3.0-or-later with its own credits. The Docker
  image includes the release pinned by each server version; `prefetch`
  downloads it on a native install.

**Sounds**

- Metronome click: ["Metronome.wav"](https://freesound.org/people/Druminfected/sounds/250552/)
  by Druminfected (Freesound). [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

**Server**

- FastAPI, Uvicorn, argon2-cffi, PyJWT and mutagen.
- [Noto Sans](https://github.com/notofonts/latin-greek-cyrillic): admin
  panel font. SIL Open Font License.
- [Material Icons](https://fonts.google.com/icons): admin panel icons.
  Apache 2.0.

## License

Copyright (C) 2026 Jotapeveloper

FisionServer is licensed under the
[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). Running a
modified version as a network service requires making its complete source
code available to the users of that service.

The BTC submodule keeps its original MIT license.
