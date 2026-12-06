# Moved: Urdu Live TV Speech-to-Text is now one repository

**This CPU edition is archived.** The CPU and GPU editions have been merged into
**[Sabeeh-Dayyan/urdu-live-stt](https://github.com/Sabeeh-Dayyan/urdu-live-stt)**.

The merged repository runs on any machine: **it uses an NVIDIA GPU when one is usable and the CPU
otherwise**, chosen automatically at start-up. If the GPU fails to load the models it switches to
the CPU by itself. The CPU settings from this edition are kept unchanged as
`config/server-cpu.yaml` there.

```bash
git clone https://github.com/Sabeeh-Dayyan/urdu-live-stt.git
cd urdu-live-stt/deploy && cp .env.example .env && nano .env && ./start.sh
```

The code in this repository's history (up to v0.2.6) remains available for reference.
