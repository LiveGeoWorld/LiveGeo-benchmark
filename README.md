<div align="center">
<h1><img src="https://livegeoworld.github.io/assets/logo.png" height="54" align="absmiddle" alt=""> LiveGeo</h1>
<p><strong>Benchmarking Geographic Agents in Continuously Evolving Worlds</strong></p>
<p>Pengcheng Zhou<sup>1,†</sup>, Xuanyu Liu<sup>2,†</sup>, Yanchen Yin<sup>3</sup>, Tianjie Ju<sup>1</sup>, Bobo Li<sup>1</sup>,<br>
Shengqiong Wu<sup>4,*</sup>, Hao Fei<sup>4</sup>, Mong-Li Lee<sup>1</sup>, Wynne Hsu<sup>1</sup></p>
<p><sup>1</sup> National University of Singapore &nbsp; · &nbsp; <sup>2</sup> Zhejiang University<br>
<sup>3</sup> Beijing University of Posts and Telecommunications &nbsp; · &nbsp; <sup>4</sup> University of Oxford<br>
<sub>† Equal contribution &nbsp; · &nbsp; * Corresponding author</sub></p>
<p>
<a href="https://arxiv.org/abs/2611.17267"><img alt="arXiv-2611.17267" src="https://img.shields.io/badge/arXiv-2611.17267-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white"></a>
<a href="https://livegeoworld.github.io/"><img alt="Project-Page" src="https://img.shields.io/badge/Project-Page-087B79?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
<a href="https://github.com/LiveGeoWorld/GeoWorld"><img alt="GeoWorld-Code" src="https://img.shields.io/badge/GeoWorld-Code-24292F?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="#quick-start"><img alt="Dataset-Quick_Start" src="https://img.shields.io/badge/Dataset-Quick_Start-2859A6?style=for-the-badge&logo=databricks&logoColor=white"></a>
</p>
<p><strong>1,237 tasks &nbsp; · &nbsp; 6 cities &nbsp; · &nbsp; 7 categories &nbsp; · &nbsp; 149 matched dynamic tasks</strong></p>
</div>

## 🎬 Watch the overview

<p align="center">
<a href="https://livegeoworld.github.io/#film"><img src="https://livegeoworld.github.io/video/apps-9.jpg" width="92%" alt="Watch the narrated introduction to LiveGeo and GeoWorld"></a><br>
<a href="https://livegeoworld.github.io/video/geoworld-livegeo-narrated.mp4"><strong>▶ Play video</strong></a> &nbsp; · &nbsp; <a href="https://livegeoworld.github.io/#case">Explore the interactive case study</a>
</p>

## 📖 Overview

**Can agents make valid geographic decisions and keep them valid as the world changes?**

In one [Cape Town task](https://livegeoworld.github.io/#case), a driver has 56 minutes to reach a pharmacy, including a mandatory 20-minute meeting along the way. That leaves 36 minutes for both driving legs. If traffic changes after the agent checks the route, will it notice and reconsider its answer?

**LiveGeo** tests this ability in Shanghai, Tokyo, Singapore, London, New York, and Cape Town. This repository provides the tasks, frozen city data, and scoring inputs. The [GeoWorld repository](https://github.com/LiveGeoWorld/GeoWorld) provides the simulator and evaluation code.

## 🌐 GeoWorld

Agents query places, routes, and local services at the current virtual time. As time advances, scheduled events can change what those tools return. GeoWorld records each interaction so evaluators can check what an agent knew when it made a decision.

<p align="center">
<a href="https://livegeoworld.github.io/#geoworld"><img src="https://raw.githubusercontent.com/LiveGeoWorld/GeoWorld/main/docs/assets/geoworld-github.png" width="98%" alt="GeoWorld connects an evolving city, agent tools, and a timestamped interaction history."></a>
</p>

## 🧭 LiveGeo Benchmark

The **1,088 static tasks** cover seven categories. Each tests a different part of geographic decision-making.

| Category | What the agent must do | Static tasks |
| --- | --- | ---: |
| Grounding | Identify a specific place from visual or textual clues. | 132 |
| Discovery | Find a destination that meets location, service, and preference requirements. | 171 |
| Mobility Planning | Check whether a journey is feasible given stops, travel modes, and deadlines. | 175 |
| Multi-Entity | Coordinate a shared plan across people with different origins and schedules. | 176 |
| Long-Horizon | Keep later activities feasible while planning a sequence of visits. | 150 |
| Safety-Aware | Use safety evidence to assess a destination and its access route. | 121 |
| Region-Aware | Account for local practices, schedules, and regional conditions. | 163 |
| **Total** | | **1,088** |

The **149 dynamic tasks** extend selected static tasks with scheduled events. Each starts from the same request and initial conditions as its static counterpart. The two replay settings differ in what else happens around the agent.

- **Task-Only Dynamics** replays events tied to the task.
- **Shared Dynamics** also replays events from the wider city. The agent must identify which updates matter to its decision.

Each dynamic task counts once across both settings, bringing the total to **1,237 instances**.

<p align="center">
<a href="https://livegeoworld.github.io/#benchmark"><img src="https://livegeoworld.github.io/assets/paper-v3/construction.png" width="98%" alt="How static tasks are constructed and extended with validated events."></a>
</p>

## 📊 Main results

Across nine models, mean success on the same 149 tasks fell from **19.1%** in the static setting to **5.7%** with task-bound events and **4.0%** with shared city events.

| Setting | Mean success | Runs observing all necessary events |
| :--- | ---: | ---: |
| Static | 19.1% | — |
| Task-Only Dynamics | 5.7% | 14.1% |
| Shared Dynamics | 4.0% | 11.8% |

Agents often missed the updates they needed to reconsider an earlier choice. Change monitoring accounted for **79.4% of attributed dynamic failures**. [Explore the paper’s findings →](https://livegeoworld.github.io/#results)

## 📦 Dataset structure

| Path | Contents |
| --- | --- |
| [`tasks.jsonl`](tasks.jsonl) | One JSON record per task, including the original user prompt. |
| `images/` | Visual inputs for Grounding tasks. |
| `environment.jsonl.gz` | Frozen city data and event records used to replay the world. |
| `evaluation.jsonl.gz` | Task definitions, scoring inputs, and per-task validation files restored during import. |

To browse prompts, download [`tasks.jsonl`](tasks.jsonl) and run the following snippet in the same directory. It uses only the Python standard library.

```python
import json

with open("tasks.jsonl", encoding="utf-8") as f:
    tasks = [json.loads(line) for line in f if line.strip()]

task = next(t for t in tasks if t["setting"] == "Dynamic")
print(task["city"], task["task_type"], task["task_id"])
print(task["user_prompt"])
```

Task IDs restart within each task type. Use `(task_type, task_id)` to identify a record in this file. The `is_checked` field tracks dataset review. Keep evaluation records separate from agent inputs during a run.

<a id="quick-start"></a>

## 🚀 Quick start

### 1. Download the data and build the import ZIP

Install [Git LFS](https://git-lfs.com/) before cloning. The two compressed tables are stored in Git LFS. The commands below fetch their contents and create a ZIP with the files at the archive root, as required by the GeoWorld importer.

```bash
git lfs install
git clone https://github.com/LiveGeoWorld/LiveGeo-benchmark.git
cd LiveGeo-benchmark
git lfs pull
python -m zipfile -c ../LiveGeo.zip tasks.jsonl environment.jsonl.gz evaluation.jsonl.gz images
cd ..
```

If either `.gz` file is only a few hundred bytes, Git has downloaded a pointer. Run `git lfs pull` successfully before building the ZIP. GitHub's **Download ZIP** adds a repository folder that the importer does not recognize.

### 2. Import the benchmark into GeoWorld

Use Python 3.10 or later. From the directory containing `LiveGeo.zip`, run the following commands in a fresh Python environment.

```bash
git clone https://github.com/LiveGeoWorld/GeoWorld.git
cd GeoWorld
python -m pip install -e .
python -m tools.import_livegeo ../LiveGeo.zip
python -m vis.server --world-id world_002 --port 8769
```

Open [World Studio](http://localhost:8769/) and select **Tasks & Evaluation** to explore the imported tasks. The importer restores each task's `task_validation.json` from `evaluation.jsonl.gz`. No separate validation download is needed.

### 3. Evaluate an agent

Follow the [GeoWorld evaluation guide](https://github.com/LiveGeoWorld/GeoWorld/blob/main/docs/evaluation.md) to configure a model. From the GeoWorld repository root, list a few imported task files, then pass the parent directory of one file and your configured model key to the runner.

```bash
find outputs/benchmarks -path '*/world_002/*/tasks/*/task.json' | head
python -m test_runner.runner --task "<task-directory>" --model "<model-key>"
```

## 📝 Citation

If you use LiveGeo in your research, please cite our paper.

```bibtex
@misc{zhou2026livegeobenchmarkinggeographicagents,
  title={LiveGeo: Benchmarking Geographic Agents in Continuously Evolving Worlds},
  author={Pengcheng Zhou and Xuanyu Liu and Yanchen Yin and Tianjie Ju and
          Bobo Li and Shengqiong Wu and Hao Fei and Mong-Li Lee and Wynne Hsu},
  year={2026},
  eprint={2611.17267},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  url={https://arxiv.org/abs/2611.17267},
}
```
