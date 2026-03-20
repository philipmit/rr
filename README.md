
<div align="center">


# RoboReason 

</div>


## 📦 File Structure

```
roboreason/
├── roboreason/         # Main package
│   ├── robometer/         # Robometer code
│   ├── sole.py            # SOLE-R1 code
│   ├── roboreward.py      # RoboReward code
│   ├── topreward.py       # TOPReward code
│   └── api_models.py      # OpenAI and Gemini APIs
├── test_videos/        # Example videos to test
├── model_checkpoints/  # Download and save model checkpoints here (see code below)
├── model_outputs/      # Videos showing model outputs
└── pyproject.toml      # Dependencies (uv)
```


## Configurations & Installation
### Quick pip install:
```bash
pip install -U roboreason
```

### You can also use [uv](https://github.com/astral-sh/uv) for dependency management.  

### 1. Clone the repository:
```bash
git clone https://github.com/philipmit/roboreason
```

### 2. Install `uv`
```bash
pip install uv
```

### 3. Sync environment
```bash
uv sync
```

### 4. Activate environment
```bash
source .venv/bin/activate
```

---

## Download model checkpoints 
```bash
cd /path/to/roboreason/

# SOLE-R1 (8B)

# Robometer (4B)
huggingface-cli download robometer/Robometer-4B \
  --local-dir ./model_checkpoints/Robometer-4B \
  --local-dir-use-symlinks False

# TOPReward (based on Qwen3-VL-8B)
huggingface-cli download Qwen/Qwen3-VL-8B-Instruct \
  --local-dir ./model_checkpoints/Qwen3-VL-8B-Instruct \
  --local-dir-use-symlinks False

# RoboReward (8B)
huggingface-cli download teetone/RoboReward-8B \
  --local-dir ./model_checkpoints/RoboReward-8B \
  --local-dir-use-symlinks False
```

---
## Quick start: Example reward generation and plotting
```python
# pip install -U roboreason
import roboreason as rr

video_paths = ['../test_videos/robosuite/robosuite_lift_example_00.mp4']
task_description="Pick up the cube from the table."

# SOLE-R1
rewards, reasoning_traces = rr.generate(model="sole-r1",  task_description=task_description, video_paths=video_paths, view_type_per_video=['external and wrist'])
output_sole = {"model": "sole-r1", "rewards": rewards[0], "reasoning_traces": reasoning_traces[0]}

# Robometer
rewards, success_probs = rr.generate(model="robometer",  task_description=task_description, video_paths=video_paths, view_type_per_video=['external'])
output_robometer = {"model": "robometer", "rewards": rewards[0]}

rr.video_plot(outputs=[output_sole, output_robometer], plot_save_path='../model_outputs/combined/robosuite_lift_example_00.mp4', video_path = video_paths[0], view_type='external and wrist', show_reasoning_traces=False, show_all_frames=False)

```

---
## Examples for all models
### SOLE-R1
```python

import roboreason as rr

rewards, reasoning_traces = rr.generate(
    model="sole-r1",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external and wrist']
)
```

### Robometer
```python

import roboreason as rr

rewards, success_probs = rr.generate(
    model="robometer",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external']
)

```

### TOPReward
```python

import roboreason as rr

rewards = rr.generate(
    model="topreward",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external']
)

```

### RoboReward
```python

import roboreason as rr

rewards, success_probs = rr.generate(
    model="roboreward",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external']
)

```

### GPT-5 (and other OpenAI models)
```python

import roboreason as rr

# requires OpenAI API key: https://developers.openai.com/api/docs/quickstart
API_KEY = "..."

rewards = rr.generate(
    model="gpt-5",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external'], 
    key=API_KEY
)
```

### Gemini-3-Pro (and other Google models)
```python

import roboreason as rr

# requires Gemini API key: https://ai.google.dev/gemini-api/docs/api-key
API_KEY = "..."

rewards = rr.generate(
    model="gemini-3-pro-preview",  
    task_description="Pick up the cube from the table.", 
    video_paths=['../test_videos/robosuite/robosuite_lift_example_00.mp4'], 
    view_type_per_video=['external'], 
    key=API_KEY
)
```

---














