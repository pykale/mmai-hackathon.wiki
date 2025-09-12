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

- Python **3.10–3.12**
- Git

### Install (conda recommended)

```bash
# 1) Clone
git clone https://github.com/pykale/mmai-hackathon.git
cd mmai-hackathon

# 2) Create & activate env (conda)
conda create -n mmai-hackathon python=3.11 -y
conda activate mmai-hackathon

# 3) Install dependencies (with tests/linters)
pip install --upgrade pip
pip install -e .[dev]

# 4) (Optional) Install PyG wheels matching your Torch/CUDA
PYG_INDEX=$(python - <<'PYG'
import torch
torch_ver = torch.__version__.split('+')[0]
cuda = torch.version.cuda
cu = f"cu{cuda.replace('.', '')}" if cuda else 'cpu'
print(f"https://data.pyg.org/whl/torch-{torch_ver}+{cu}.html")
PYG
)
echo "Using PyG index: $PYG_INDEX"
pip install torch-geometric torch-scatter torch-sparse torch-cluster torch-spline-conv -f "$PYG_INDEX"

# 5) (Optional) Pre-commit and tests
pre-commit install
pytest
```

To inspect your Torch/CUDA build:

```bash
python - <<'PYINFO'
import torch
print('Torch:', torch.__version__)
print('CUDA version:', torch.version.cuda)
print('CUDA available:', torch.cuda.is_available())
PYINFO
```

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
