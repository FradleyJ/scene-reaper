# CAPTION SYSTEM IMPLEMENTATION RULES
## Mandatory Checklist for Claude

**Document Version**: 1.0  
**Created**: December 25, 2025  
**Status**: MANDATORY - All rules must be followed

---

## 🚨 PRE-PROCESSING CHECKS (Before ANY Video Processing)

### Check 1: Detect Burned-In Text
```
□ Scan source video for existing text/captions
□ Sample frames at 0s, 25%, 50%, 75%, 100% of duration
□ Run OCR on bottom 40% of each frame
□ If text detected in 3+ frames → REJECT VIDEO
□ Log rejection reason: "Source has burned-in captions"
```

**Code Required**:
```python
def has_burned_in_text(video_path: str) -> bool:
    """
    Returns True if video has burned-in captions/text.
    REJECT these videos - do not process.
    """
    # Implementation required
    pass
```

### Check 2: Detect Compilations (CRITICAL)
```
□ Count scene changes using FFmpeg (threshold 0.3)
□ If scene_changes > 3 → REJECT as compilation
□ If scene_changes > 2 AND duration < 30s → REJECT
□ If consecutive scenes look completely different → REJECT
□ Log rejection reason: "Compilation video detected"
```

**Why Compilations Fail:**
- Hook only covers first clip
- No narrative arc across multiple clips  
- Intermediate/outro voiceovers don't connect
- Different locations, people, events stitched together

**Scene Detection Code:**
```python
import subprocess
import re

def count_scene_changes(video_path: str, threshold: float = 0.3) -> int:
    """Count scene changes using FFmpeg."""
    cmd = [
        'ffmpeg', '-i', video_path,
        '-filter:v', f"select='gt(scene,{threshold})',showinfo",
        '-f', 'null', '-'
    ]
    result = subprocess.run(cmd, capture_output=True, text=True)
    return len(re.findall(r'showinfo', result.stderr))

def is_compilation(video_path: str, duration: float) -> tuple[bool, str]:
    """Check if video is a compilation."""
    scene_changes = count_scene_changes(video_path)
    
    if scene_changes > 3:
        return True, f"Too many scenes ({scene_changes} > 3)"
    
    if scene_changes > 2 and duration < 30:
        return True, f"Too many scenes for short video ({scene_changes} in {duration}s)"
    
    return False, "OK"
```

### Check 3: Verify Video Format
```
□ Resolution must be 1080x1920 (9:16 vertical)
□ Duration must be 5-120 seconds
□ Must have audio track
□ If any check fails → REJECT VIDEO
```

---

## 🎙️ VOICEOVER GENERATION RULES

### Rule 1: Complete Sentences Only
```
□ Every voiceover script MUST be a complete sentence
□ Must contain: Subject + Verb + Object
□ Minimum 6 words, Maximum 20 words
□ Must make grammatical sense when read alone
```

**BANNED** (Fragments):
```
❌ "Staff shows boss cloudy"
❌ "Restaurant water. They run"
❌ "Guy thinks he's safe"
❌ "The faucet, watch. Clear's"
```

**REQUIRED** (Complete Sentences):
```
✅ "This restaurant worker is showing their boss the cloudy tap water"
✅ "Watch what happens when they run the faucet"
✅ "This guy has absolutely no idea what's about to happen"
```

### Rule 2: Voice Model Configuration
```
Model: models/gemini-2.5-pro-preview-tts

Prompt (USE EXACTLY):
"Gen Z Storytime Narrator. Your tone should be conversational 
and energetic, as if you're excitedly telling a friend about 
a wild video you just saw. Avoid a formal or polished announcer voice."
```

### Rule 3: Script Validation
```python
def validate_voiceover_script(script: str) -> tuple[bool, str]:
    """
    Validate script before sending to TTS.
    Returns (is_valid, error_message)
    """
    words = script.split()
    
    # Check minimum length
    if len(words) < 6:
        return False, f"Too short ({len(words)} words). Minimum 6 words required."
    
    # Check maximum length
    if len(words) > 20:
        return False, f"Too long ({len(words)} words). Maximum 20 words."
    
    # Check for sentence-ending punctuation
    if not script.rstrip().endswith(('.', '!', '?')):
        return False, "Must end with punctuation (. ! ?)"
    
    # Check it's not a fragment (basic heuristic)
    has_verb = any(word.lower() in ['is', 'are', 'was', 'were', 'has', 'have', 
                                      'does', 'do', 'did', 'will', 'would', 'could',
                                      'should', 'watch', 'see', 'look', 'shows',
                                      'happens', 'gets', 'goes', 'comes'] 
                   for word in words)
    if not has_verb:
        return False, "Appears to be a fragment. Must be complete sentence with verb."
    
    return True, "OK"
```

---

## 📝 WORD GROUPING RULES (CRITICAL)

### Rule 1: Respect Sentence Boundaries
```
□ NEVER show words from the next sentence in current caption
□ When sentence ends (. ? !), ALWAYS start new caption line
□ Each caption line must be self-contained
```

**WRONG**:
```
Caption: "THE FAUCET, WATCH. CLEAR'S"
         ↑ Sentence 1 ends  ↑ This is from sentence 2!
```

**CORRECT**:
```
Caption 1: "THE FAUCET, WATCH."  (Sentence 1 complete)
Caption 2: "IT CLEARS UP"        (Sentence 2 starts fresh)
```

### Rule 2: Maximum Words Per Line
```
□ Maximum 5 words per caption line (was 4, now 5)
□ BUT sentence boundary takes priority over word count
□ If sentence ends at word 3, start new line at word 4
```

### Rule 3: Implementation Code
```python
def group_words_into_lines(
    words: List[TimedWord], 
    max_words: int = 5
) -> List[CaptionLine]:
    """
    Group words into caption lines.
    
    CRITICAL RULES:
    1. Maximum 5 words per line
    2. ALWAYS break at sentence boundaries (. ? !)
    3. NEVER include words from next sentence
    """
    lines = []
    current_words = []
    
    for word in words:
        current_words.append(word)
        
        # Check for sentence boundary (HIGHEST PRIORITY)
        word_text = word.word.strip()
        is_sentence_end = (
            word_text.endswith('.') or 
            word_text.endswith('?') or 
            word_text.endswith('!')
        )
        
        # Start new line if:
        should_break = (
            len(current_words) >= max_words or  # Hit word limit
            is_sentence_end                      # Sentence ended (MANDATORY)
        )
        
        if should_break and current_words:
            lines.append(CaptionLine(words=current_words.copy()))
            current_words = []
    
    # Don't forget remaining words
    if current_words:
        lines.append(CaptionLine(words=current_words))
    
    return lines
```

---

## 🎨 CAPTION STYLING (Validated - Do Not Change)

### Style Configuration
```python
CAPTION_CONFIG = {
    # Video dimensions
    "video_width": 1080,
    "video_height": 1920,
    
    # Font
    "font_name": "DejaVu Sans",
    "font_size": 50,
    
    # Current word treatment
    "current_word_scale": 120,      # 120% size
    "current_outline_width": 5,     # Thicker outline
    
    # Normal word treatment  
    "normal_outline_width": 4,
    
    # Colors (ASS format: &HBBGGRR)
    "text_color": "&H00FFFFFF",       # White
    "outline_color": "&H00000000",    # Black
    "underline_color": "&H00FF00FF",  # Purple/Magenta
    
    # Position
    "margin_bottom": 420,             # Default position
    "margin_bottom_if_conflict": 700, # If source has bottom text
    "underline_margin": 370,
    
    # Formatting
    "max_words_per_line": 5,          # UPDATED from 4
    "all_caps": True,
}
```

### ASS Style Lines (Copy Exactly)
```ass
Style: Default,DejaVu Sans,50,&H00FFFFFF,&H00FFFFFF,&H00000000,&H00000000,1,0,0,0,100,100,0,0,1,4,2,2,10,10,420,1
Style: Bar,DejaVu Sans,18,&H00FF00FF,&H00FF00FF,&H00FF00FF,&H00000000,1,0,0,0,100,100,0,0,1,0,0,2,10,10,370,1
```

---

## 📍 CAPTION POSITIONING RULES

### Rule 1: Detect Text Conflicts
```
□ Before rendering, check if source video has text in bottom region
□ If conflict detected, move captions HIGHER
```

### Rule 2: Position Values
```
Default (no conflict):     MarginV = 420
If bottom text detected:   MarginV = 700
If center text detected:   MarginV = 200
```

### Rule 3: Implementation
```python
def get_caption_position(video_path: str) -> int:
    """
    Determine safe caption position based on source video content.
    Returns MarginV value.
    """
    if has_bottom_text(video_path):
        return 700  # Move captions higher
    elif has_center_text(video_path):
        return 200  # Move captions lower
    else:
        return 420  # Default position
```

---

## ⏱️ TIMESTAMP RULES

### Rule 1: Use Whisper for Word Timing
```
□ Always use Whisper with word_timestamps=True
□ Model: "base" for speed, "medium" for accuracy
□ Language: "en"
```

### Rule 2: Timestamp Code
```python
import whisper

def get_word_timestamps(audio_path: str) -> List[TimedWord]:
    model = whisper.load_model("base")
    result = model.transcribe(
        audio_path,
        word_timestamps=True,
        language="en"
    )
    
    words = []
    for segment in result["segments"]:
        for word_info in segment.get("words", []):
            words.append(TimedWord(
                word=word_info["word"].strip().upper(),
                start=word_info["start"],
                end=word_info["end"]
            ))
    return words
```

---

## ✅ VALIDATION CHECKLIST (Before Render)

Run these checks before final render:

```
□ 1. Source video has NO burned-in text
□ 2. Voiceover script is complete sentence (6-20 words)
□ 3. Voiceover script ends with punctuation
□ 4. Word grouping respects sentence boundaries
□ 5. No caption line has words from multiple sentences
□ 6. Caption position doesn't conflict with source text
□ 7. All words are ALL CAPS
□ 8. Whisper timestamps are available for all words
```

---

## 🔄 COMPLETE PIPELINE ORDER

```
1. DOWNLOAD VIDEO
   └── yt-dlp with --no-write-subs --no-embed-subs

2. PRE-FLIGHT CHECKS
   ├── □ Check for burned-in text → REJECT if found
   ├── □ Verify 1080x1920 resolution
   └── □ Verify audio track exists

3. GENERATE VOICEOVER SCRIPT
   ├── □ Must be complete sentence
   ├── □ 6-20 words
   ├── □ Validate before TTS
   └── □ Use Gemini TTS with Gen Z narrator prompt

4. GET WORD TIMESTAMPS  
   └── □ Whisper with word_timestamps=True

5. GROUP WORDS INTO LINES
   ├── □ Max 5 words per line
   ├── □ BREAK at sentence boundaries (. ? !)
   └── □ NEVER cross sentence boundaries

6. DETERMINE CAPTION POSITION
   ├── □ Check for source text conflicts
   └── □ Adjust MarginV if needed

7. GENERATE ASS FILE
   ├── □ Use validated style settings
   └── □ Apply correct position

8. RENDER VIDEO
   ├── □ Add voiceover with audio ducking
   ├── □ Burn ASS captions
   └── □ Add watermark

9. QUALITY CHECK
   ├── □ Captions don't overlap source text
   ├── □ Words appear when spoken (not before)
   └── □ Sentences are complete and readable
```

---

## 🚫 COMMON MISTAKES TO AVOID

### Mistake 1: Processing Videos with Burned-In Captions
```
WRONG: Process any video from the queue
RIGHT: Check for burned-in text FIRST, reject if found
```

### Mistake 2: Fragment Voiceovers
```
WRONG: "Staff shows boss cloudy"
RIGHT: "This staff member is showing their boss the cloudy water"
```

### Mistake 3: Showing Future Words
```
WRONG: "WATCH. CLEAR'S" (CLEAR'S hasn't been spoken yet)
RIGHT: "WATCH." (sentence complete, next sentence on new line)
```

### Mistake 4: Ignoring Sentence Boundaries
```
WRONG: Group every 4 words regardless of punctuation
RIGHT: Always break at . ? ! even if line has fewer words
```

### Mistake 5: Wrong Caption Position
```
WRONG: Always use MarginV=420
RIGHT: Check for conflicts, adjust position if needed
```

---

## 📋 QUICK REFERENCE CARD

```
┌─────────────────────────────────────────────────┐
│           CAPTION RULES - QUICK REF             │
├─────────────────────────────────────────────────┤
│ Pre-Check:   Reject videos with burned-in text  │
│ Voiceover:   Complete sentences, 6-20 words     │
│ Words/Line:  Maximum 5 (break at sentences)     │
│ Sentences:   NEVER cross boundaries             │
│ Position:    420 default, 700 if conflict       │
│ Font:        DejaVu Sans, 50px                  │
│ Current:     120% scale, 5px outline            │
│ Underline:   Purple (#FF00FF)                   │
│ Case:        ALL CAPS                           │
│ Voice:       Gemini TTS, Gen Z narrator         │
└─────────────────────────────────────────────────┘
```

---

## ⚠️ FAILURE CONDITIONS

If ANY of these occur, STOP and FIX:

1. **Caption overlaps source text** → Adjust position or reject video
2. **Words appear before spoken** → Fix sentence boundary grouping
3. **Voiceover is fragment** → Rewrite as complete sentence
4. **Captions unreadable** → Check styling, position, conflicts
5. **Gibberish/hallucinated words appear** → Filter against original script
6. **Captions extend beyond voiceover** → Limit to voiceover duration

---

## 🔇 WHISPER HALLUCINATION FILTERING (NEW)

### Problem
Whisper can hallucinate words during:
- Silent sections
- Background noise
- End of audio
- Credits/outro music

### Solution: Filter Against Original Script
```python
def filter_hallucinated_words(
    words: List[TimedWord], 
    original_script: str
) -> List[TimedWord]:
    """
    CRITICAL: Only keep words that exist in the original voiceover script.
    
    This prevents gibberish like "DAWNV UNREAL RISE DOOLEY EDUCATOR"
    from appearing in captions.
    """
    # Normalize script words
    script_words = set()
    for word in original_script.upper().split():
        # Remove punctuation
        clean = word.strip('.,!?"\'-')
        if clean:
            script_words.add(clean)
    
    # Filter Whisper output
    filtered = []
    for word in words:
        clean_word = word.word.strip('.,!?"\'-').upper()
        
        if clean_word in script_words:
            filtered.append(word)
        else:
            print(f"⚠️ FILTERED HALLUCINATION: '{word.word}' at {word.start:.2f}s")
    
    return filtered
```

### Rule: Always Filter
```
□ Pass original voiceover script to filtering function
□ Remove any word not in original script
□ Log all filtered words for debugging
□ If >20% of words filtered, investigate audio quality
```

---

## ⏱️ CAPTION DURATION LIMITS (NEW)

### Problem
Captions can extend beyond voiceover, showing gibberish at end of video.

### Solution: Hard Stop at Voiceover End
```python
def get_voiceover_end_time(words: List[TimedWord]) -> float:
    """
    Returns the timestamp when the last real word ends.
    Captions MUST NOT appear after this time.
    """
    if not words:
        return 0.0
    return words[-1].end

def limit_caption_duration(
    lines: List[CaptionLine], 
    max_time: float
) -> List[CaptionLine]:
    """
    Remove any caption lines that extend beyond max_time.
    """
    return [line for line in lines if line.start < max_time]
```

### Rule: Enforce Duration
```
□ Calculate voiceover end time from filtered Whisper words
□ Remove ALL captions after voiceover ends
□ Never show captions during silent/music sections
□ For compilations, only caption during actual voiceover segments
```

---

## 📐 RESOLUTION VALIDATION (NEW)

### Required Resolution
```
Width:  1080px
Height: 1920px
Aspect: 9:16 (vertical)
```

### Validation Code
```python
def validate_resolution(video_path: str) -> tuple[bool, str]:
    width, height = get_video_dimensions(video_path)
    
    if width == 1080 and height == 1920:
        return True, "OK"
    elif width == 720 and height == 1280:
        return False, "720p video - upscale to 1080p or adjust caption sizing"
    else:
        return False, f"Unexpected resolution: {width}x{height}"
```

### Rule: Check Resolution First
```
□ Validate resolution before processing
□ 1080x1920 → Process normally
□ 720x1280 → Scale caption sizes down by 0.67x OR upscale video
□ Other → Reject or handle specially
```

---

**END OF CHECKLIST**

Claude must follow ALL rules in this document when implementing the caption system. No exceptions.
