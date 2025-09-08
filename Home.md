# MultimodalAI’25 Mini-Hackathon — Wiki Home

Welcome! This wiki is the central hub for the **Mini-Hackathon on Multimodal AI**, held with the **Third Workshop on Multimodal AI (MultimodalAI’25)**.

---

## At a glance

- **Theme:** *Building Modular Python Components for Multimodal Data Infrastructure*
- **When & Where:** **15 September 2025** · **Torrington Place (1–19), London, UK**
- **Who can join:** Open to **MultimodalAI’25 workshop attendees** (workshop registration is closed)
- **Bring:** A Wi-Fi-enabled laptop and a **GitHub** account

---

## Quick links

- 🏠 **Hackathon page:** <https://multimodalai.github.io/multimodalai25/hackathon/>
- 💻 **Base code repository:** <https://github.com/pykale/mmai-hackathon>

---

## Participation

To participate fully:

- Bring your own laptop (Wi-Fi capable).
- Have a GitHub account ready: <https://github.com/signup>.
- If you registered for the workshop, you should have received an email to sign up for the mini-hackathon.

Contact the organisers: **ukomain-mmai25@googlegroups.com**

---

## What you’ll build (theme)

Create **modular Python components** that make multimodal data work smoother:

- Reusable **loaders** for different data types (imaging, text, signals, tabular, graphs)
- **Preprocessing** blocks that handle missing/heterogeneous inputs
- **Integration/fusion** utilities that are scalable, extensible, and generalisable

Aim for small, composable modules with clear interfaces and tests so teams can mix-and-match quickly.

---

## Schedule (4-hour block)

- **10 min** — Introduction  
- **20 min** — Team formation & idea initialization  
- **60 min** — Hack Session 1  
- **20 min** — Feedback & break  
- **60 min** — Hack Session 2  
- **20 min** — Demo preparation  
- **40 min** — Presentations & awards

---

## Getting started (base code)

> The repository provides a minimal, ready-to-extend Python setup for the hackathon.

### Requirements

- Python **3.9–3.12**
- Git

### Install (venv + pip)

```bash
# 1) Clone
git clone https://github.com/pykale/mmai-hackathon.git
cd mmai-hackathon

# 2) Create & activate a virtual env
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 3) Upgrade pip
pip install --upgrade pip

# 4) (Recommended) Install PyKale with all extras first
pip install "git+https://github.com/pykale/pykale@main[full]"

# 5) Install this project in editable mode
pip install -e .
```

### Torch Geometric (optional)

Follow the official PyG instructions for your **PyTorch/CUDA** version (URL will differ by version):

```bash
# Example (adjust the URL to match your torch / CUDA build)
pip install torch-geometric torch-scatter torch-sparse torch-cluster torch-spline-conv \
  -f https://data.pyg.org/whl/torch-2.6.0+cpu.html
```

### Conda or uv (alternatives)

```bash
# conda
conda create -n mmai-hackathon python=3.10
conda activate mmai-hackathon
pip install -e .

# uv
uv venv .venv
source .venv/bin/activate
uv pip install -e .
```

(Optional) Install pre-commit hooks and run tests:

```bash
pre-commit install
pytest
```

---

## Contributing during the hack

- Use **Issues** / **Discussions** on the repo to coordinate tasks, define module interfaces, and share references.
- Keep components **small, well-documented, and testable**.
- Prefer **clear function signatures** and **docstrings**; include minimal examples or CLI snippets where useful.

---

## Organisers & base-code authors

- Shuo Zhou
- Xianyuan Liu
- Wenrui Fan
- Mohammod N. I. Suvon
- L. M. Riza Rizky

---

## Code of Conduct & Contact

Please follow the event’s Code of Conduct and site guidelines linked from the workshop pages.  
Questions? **ukomain-mmai25@googlegroups.com**

