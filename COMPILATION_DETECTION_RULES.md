# COMPILATION VIDEO DETECTION - FEEDBACK & RULES
## Why Compilations Are Problematic + Detection Improvements

---

## ❌ WHY COMPILATIONS DON'T WORK

### The Problem with Video 7580621042016898335 (Icy Wipeouts)

This video is a **compilation** of 6+ different doorbell camera clips:
- Clip 1: Guy in yellow shirt slips (0-5s)
- Clip 2: Different house, person in teal hoodie (6-12s)
- Clip 3: Dog at snowy door (13-20s)
- Clip 4: Different porch, person falls (21-27s)
- Clip 5: Night scene, different house (28-38s)
- Clip 6: Night scene, another person (39-45s)

### Why This Breaks Our System

| Issue | Explanation |
|-------|-------------|
| **Hook only covers first clip** | "Doorbell cams catch icy wipeouts" describes the compilation, not a single story |
| **No narrative arc** | Each clip is independent - no setup/payoff structure |
| **Intermediate voiceover meaningless** | At 22.5s we're on clip 4 - the hook doesn't connect |
| **Outro doesn't resolve anything** | There's no story to conclude |
| **Viewer confusion** | Voiceover sounds disconnected from rapidly changing content |

### What We Want Instead

**Single-scene videos** with:
- One continuous story/event
- Clear beginning, middle, end
- Voiceover that tracks the action
- Natural places for hook/intermediate/outro

---

## 🔍 WHY DETECTION FAILED

### Current Detection Method: Rapid Frame Change

The existing detection looks for **rapid scene switches** - many cuts in quick succession.

### Why It Missed This Compilation

1. **Clips are 5-10 seconds each** - Not "rapid" enough
2. **Similar content** - All doorbell cams, snowy scenes, similar lighting
3. **Threshold too high** - Needed more scene changes to trigger
4. **Scene similarity** - Many clips look similar (porch + snow + person)

### The Icy Wipeouts Had:
- ~6 scene changes in 45 seconds
- Average clip length: 7.5 seconds
- This is **moderate** pacing, not "rapid"

---

## 🛠️ IMPROVED COMPILATION DETECTION

### Method 1: Scene Change COUNT Threshold

```python
def is_compilation_by_scene_count(video_path: str, duration: float) -> bool:
    """
    Detect compilations by counting total scene changes.
    
    Rule: More than 3 scene changes in any video = compilation
    """
    scene_changes = detect_scene_changes(video_path)
    
    # Hard limit: More than 3 distinct scenes = compilation
    if len(scene_changes) > 3:
        return True
    
    return False
```

### Method 2: Scene Change RATE

```python
def is_compilation_by_rate(video_path: str, duration: float) -> bool:
    """
    Detect compilations by scene change frequency.
    
    Rule: More than 1 scene change per 15 seconds = compilation
    """
    scene_changes = detect_scene_changes(video_path)
    changes_per_15s = len(scene_changes) / (duration / 15)
    
    if changes_per_15s > 1.0:
        return True
    
    return False
```

### Method 3: Visual Similarity Check

```python
def is_compilation_by_visual_diff(video_path: str) -> bool:
    """
    Detect compilations by checking if scenes look completely different.
    
    Compilations have scenes with different:
    - Locations (different houses)
    - Lighting conditions
    - Camera angles
    - People/subjects
    """
    scenes = extract_scene_keyframes(video_path)
    
    for i in range(len(scenes) - 1):
        similarity = compute_visual_similarity(scenes[i], scenes[i+1])
        
        # If any two consecutive scenes are very different
        if similarity < 0.3:  # 30% similar = different location
            return True
    
    return False
```

### Method 4: COMBINED Detection (RECOMMENDED)

```python
def is_compilation(video_path: str) -> tuple[bool, str]:
    """
    Combined compilation detection using multiple signals.
    
    Returns: (is_compilation, reason)
    """
    duration = get_video_duration(video_path)
    scene_changes = detect_scene_changes(video_path)
    
    # Rule 1: Hard scene count limit
    if len(scene_changes) > 3:
        return True, f"Too many scenes ({len(scene_changes)} detected, max 3)"
    
    # Rule 2: Rate check for shorter videos
    if duration < 30 and len(scene_changes) > 2:
        return True, f"Too many scenes for short video ({len(scene_changes)} in {duration}s)"
    
    # Rule 3: Visual discontinuity
    if has_visual_discontinuity(video_path, scene_changes):
        return True, "Scenes appear to be from different locations/sources"
    
    return False, "OK - appears to be single continuous scene"
```

---

## 📋 CLI CLAUDE CHECKLIST - COMPILATION FILTERING

### Pre-Processing Check (BEFORE any video processing)

```
□ 1. Count scene changes in video
□ 2. If scene_changes > 3 → REJECT as compilation
□ 3. If scene_changes > 2 AND duration < 30s → REJECT
□ 4. If consecutive scenes look completely different → REJECT
□ 5. Log rejection reason for debugging
```

### Scene Change Detection Settings

```python
SCENE_DETECTION_CONFIG = {
    # Threshold for detecting a scene change (0-1)
    # Lower = more sensitive
    "threshold": 0.3,
    
    # Minimum time between scene changes to count as separate
    "min_scene_duration": 1.0,  # seconds
    
    # Maximum allowed scenes for single-event video
    "max_scenes": 3,
    
    # Maximum scene changes per 15 seconds
    "max_rate": 1.0,
}
```

### FFmpeg Scene Detection Command

```bash
# Detect scene changes using FFmpeg
ffmpeg -i video.mp4 -filter:v "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep showinfo

# Or using Python with scenedetect library
from scenedetect import detect, ContentDetector
scenes = detect('video.mp4', ContentDetector(threshold=30))
```

### Rejection Logic

```python
def should_process_video(video_path: str) -> tuple[bool, str]:
    """
    Pre-flight check including compilation detection.
    """
    # ... existing checks (burned-in text, resolution, etc.)
    
    # NEW: Compilation check
    is_comp, reason = is_compilation(video_path)
    if is_comp:
        return False, f"REJECTED: Compilation video - {reason}"
    
    return True, "OK"
```

---

## 🚫 VIDEO TYPES TO REJECT

### Reject: Compilations
- Multiple unrelated clips
- "Best of" videos
- Montages
- Reaction compilations
- Fails compilations

### Reject: Too Many Scene Changes
- More than 3 scene changes total
- More than 1 scene change per 15 seconds
- Rapid-fire editing style

### Accept: Single-Event Videos
- One continuous recording
- Single location
- One story/event
- Natural beginning/middle/end
- 0-2 scene changes (e.g., camera angle switch within same event)

---

## 📊 DETECTION EXAMPLES

### ✅ ACCEPT: Single Event
```
Video: Baby eating steak
Scene changes: 0
Duration: 10s
Content: Same baby, same high chair, continuous shot
Result: ACCEPT ✅
```

### ✅ ACCEPT: Minor Scene Change
```
Video: Person opening door, package revealed
Scene changes: 1 (door opens, cut to package)
Duration: 15s
Content: Same location, same event
Result: ACCEPT ✅
```

### ❌ REJECT: Compilation
```
Video: Icy wipeouts doorbell cam
Scene changes: 6
Duration: 45s
Content: 6 different houses, 6 different people
Result: REJECT ❌ - Too many scenes (6 > 3)
```

### ❌ REJECT: Rapid Compilation
```
Video: Funny pet moments
Scene changes: 12
Duration: 30s
Content: Different pets, different homes
Result: REJECT ❌ - Scene rate too high (12/30s = 0.4/s)
```

---

## 🔧 IMPLEMENTATION FOR CLI CLAUDE

### Step 1: Add Scene Detection Function

```python
import subprocess
import re

def count_scene_changes(video_path: str, threshold: float = 0.3) -> int:
    """
    Count scene changes using FFmpeg scene detection.
    """
    cmd = [
        'ffmpeg', '-i', video_path,
        '-filter:v', f"select='gt(scene,{threshold})',showinfo",
        '-f', 'null', '-'
    ]
    
    result = subprocess.run(cmd, capture_output=True, text=True)
    
    # Count "showinfo" lines in stderr (each = 1 scene change)
    scene_count = len(re.findall(r'showinfo', result.stderr))
    
    return scene_count
```

### Step 2: Add to Pre-Processing Pipeline

```python
def preprocess_video(video_path: str) -> tuple[bool, str]:
    """
    All pre-processing checks before editing.
    """
    # Check 1: Burned-in text
    if has_burned_in_text(video_path):
        return False, "Has burned-in captions"
    
    # Check 2: Resolution
    if not is_valid_resolution(video_path):
        return False, "Wrong resolution"
    
    # Check 3: Duration
    duration = get_duration(video_path)
    if duration > 60:
        return False, f"Too long ({duration}s > 60s)"
    
    # Check 4: COMPILATION DETECTION (NEW)
    scene_changes = count_scene_changes(video_path)
    if scene_changes > 3:
        return False, f"Compilation detected ({scene_changes} scene changes)"
    
    if duration < 30 and scene_changes > 2:
        return False, f"Too many scenes for short video ({scene_changes} in {duration}s)"
    
    return True, "OK"
```

### Step 3: Log Rejections

```python
def log_rejection(video_id: str, reason: str):
    """
    Log rejected videos for review.
    """
    print(f"⚠️ REJECTED {video_id}: {reason}")
    
    # Optionally write to file
    with open("rejected_videos.log", "a") as f:
        f.write(f"{datetime.now()} | {video_id} | {reason}\n")
```

---

## ✅ QUICK REFERENCE

```
┌─────────────────────────────────────────────────────────────┐
│            COMPILATION DETECTION RULES                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  REJECT IF:                                                  │
│  □ Scene changes > 3                                         │
│  □ Scene changes > 2 AND duration < 30s                      │
│  □ Scene rate > 1 change per 15 seconds                      │
│  □ Consecutive scenes from different locations               │
│                                                              │
│  ACCEPT IF:                                                  │
│  □ 0-3 scene changes                                         │
│  □ Single continuous location                                │
│  □ One story/event                                           │
│                                                              │
│  DETECTION:                                                  │
│  □ Use FFmpeg scene filter (threshold 0.3)                   │
│  □ Count total scene changes                                 │
│  □ Check for visual discontinuity                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 ACTION ITEMS FOR CLI CLAUDE

1. **Add scene counting** using FFmpeg or scenedetect library
2. **Implement rejection logic** with max 3 scenes threshold
3. **Add to pre-processing pipeline** before any editing starts
4. **Log rejected compilations** for review
5. **Test on known compilations** to verify detection works

---

**Document Created**: December 25, 2025
**Issue Source**: Video 7580621042016898335 (Icy Wipeouts)
**Root Cause**: Compilation not detected, voiceover didn't match content
