# BUILD INSTRUCTIONS: Screen Print Design Generator CLI

## Project Overview
Build a command-line Python tool that generates high-contrast black and white PNG images suitable for screen printing. The tool should use Claude API for prompt engineering and CPU-based Stable Diffusion for image generation.

## Technical Requirements

### Hardware Context
- **CPU-only inference** (AMD Radeon HD 5800 GPU cannot run modern AI frameworks)
- Target generation time: 15-60 seconds per image using LCM models
- Minimum 8GB RAM recommended

### Core Technologies
- **Python 3.8+**
- **Claude API** (Anthropic SDK) for prompt engineering and refinement
- **Stable Diffusion** with LCM-LoRA for fast CPU inference
- **Typer** for CLI interface
- **Pillow (PIL)** for image post-processing

### Dependencies to Install
```
anthropic
typer
pillow
diffusers
transformers
torch
```

## Project Structure

Create the following file structure:

```
screen-print-designer/
├── screen_print_designer.py    # Main CLI application
├── requirements.txt            # Python dependencies
├── README.md                   # User documentation
├── .env.example               # API key template
└── config.py                  # Configuration and style presets
```

## File Specifications

### 1. requirements.txt
```
anthropic>=0.21.0
typer>=0.9.0
pillow>=10.0.0
diffusers>=0.25.0
transformers>=4.36.0
torch>=2.1.0
```

### 2. config.py
Create a configuration module with:

- **STYLE_PRESETS dictionary** containing three styles:
  - `celtic`: Celtic knotwork, ornamental, intricate patterns
  - `hardcore`: Punk rock, aggressive, stencil art, DIY aesthetic
  - `combined`: Celtic borders with hardcore center imagery

- Each style preset should include:
  - `suffix`: Style keywords to append to prompts
  - `negative`: Negative prompt terms to exclude unwanted elements

- **DEFAULT_SETTINGS**:
  - `model_id`: "runwayml/stable-diffusion-v1-5"
  - `lora_weights`: "latent-consistency/lcm-lora-sdv1-5"
  - `default_size`: 1024
  - `default_steps`: 4
  - `default_threshold`: 128
  - `guidance_scale`: 1.0

Example structure:
```python
STYLE_PRESETS = {
    "celtic": {
        "suffix": "celtic knotwork, intricate interlocking patterns, black and white line art, ornamental, symmetrical, clean vector lines",
        "negative": "color, gradients, soft shadows, blur, realistic, photographic, grey tones"
    },
    # ... other styles
}
```

### 3. screen_print_designer.py

Build a comprehensive CLI application with the following components:

#### ClaudePromptEnhancer Class
- Initialize with Anthropic client
- Method: `enhance_prompt(description: str, style: str) -> tuple[str, str]`
  - Takes user description and style
  - Calls Claude API with system prompt about screen printing requirements
  - Returns (positive_prompt, negative_prompt)
  - Use model: "claude-sonnet-4-5-20250929"
  - System prompt should emphasize: high contrast, black and white, vector style, clean lines

#### ImageGenerator Class
- Initialize Stable Diffusion pipeline with:
  - Base model: "runwayml/stable-diffusion-v1-5"
  - LCM-LoRA weights: "latent-consistency/lcm-lora-sdv1-5"
  - LCMScheduler for fast inference
  - CPU device
  - torch.float32 dtype
  - safety_checker=None

- Method: `generate(prompt: str, negative: str, steps: int, size: int) -> PIL.Image`
  - Generate image with specified parameters
  - Use guidance_scale=1.0 (optimal for LCM)
  - Return PIL Image object

#### ImageProcessor Class
- Method: `process_for_screen_printing(image: PIL.Image, threshold: int) -> PIL.Image`
  - Convert to grayscale
  - Enhance contrast by 1.5x
  - Apply auto-contrast
  - Apply hard threshold (0 or 255, no grays)
  - Return binary black and white image

- Method: `resize_for_print(image: PIL.Image, dpi: int, inches: int) -> PIL.Image`
  - Calculate target pixels: dpi × inches
  - Resize using LANCZOS resampling
  - Return resized image

#### CLI Commands (using Typer)

**Command: generate**
- Arguments:
  - `description` (required): Text description of what to generate
- Options:
  - `--style, -s`: Style preset (celtic/hardcore/combined) [default: hardcore]
  - `--output, -o`: Output file path [default: output.png]
  - `--threshold, -t`: Black/white threshold 0-255 [default: 128]
  - `--size`: Image size in pixels [default: 1024]
  - `--steps`: Inference steps [default: 4]
  - `--skip-claude`: Skip Claude prompt enhancement [flag]
  - `--dpi`: Output DPI for print sizing [default: 300]
  - `--print-inches`: Target print size in inches [default: 12]

- Workflow:
  1. Validate ANTHROPIC_API_KEY if not --skip-claude
  2. Print status messages with emojis (🎨, 📝, 🖼️, ⚡, ✅)
  3. Enhance prompt with Claude OR use basic style suffix
  4. Initialize and run image generation with progress indicator
  5. Post-process image for screen printing
  6. Resize to print dimensions
  7. Save PNG with optimization and DPI metadata
  8. Print success message with file info

**Command: setup**
- Check for required packages
- Verify ANTHROPIC_API_KEY environment variable
- Print status of installation
- Provide helpful setup instructions

**Command: batch** (bonus feature)
- Generate multiple variations
- Accept CSV or JSON input file
- Save to numbered output files

#### Error Handling
- Graceful handling of missing API key
- Clear error messages for missing dependencies
- Timeout handling for slow generation
- File write permission errors

#### Progress Indicators
- Show progress during model loading
- Show progress during image generation
- Use typer.progressbar() or simple status messages

### 4. README.md

Create comprehensive user documentation including:

- **Project description**: What it does and why
- **Hardware note**: Explains AMD HD 5800 limitation and CPU approach
- **Installation steps**:
  1. Clone/download
  2. Create virtual environment
  3. Install dependencies
  4. Set ANTHROPIC_API_KEY
  5. Run setup command
- **Quick start examples**:
  - Basic generation
  - Each style preset
  - Custom parameters
- **Command reference**: Full documentation of all commands and options
- **Style guide**: Descriptions of each style preset with example outputs
- **Troubleshooting**: Common issues and solutions
- **Expected performance**: Generation times by CPU class

### 5. .env.example
```
# Copy this to .env and add your actual API key
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

## Implementation Details

### Claude API Integration
```python
from anthropic import Anthropic

client = Anthropic()  # Reads ANTHROPIC_API_KEY from environment

response = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=500,
    system="[System prompt about screen printing requirements]",
    messages=[{
        "role": "user",
        "content": "[User prompt with description and style]"
    }]
)

prompt_text = response.content[0].text
```

### Stable Diffusion Setup
```python
from diffusers import StableDiffusionPipeline, LCMScheduler
import torch

pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float32,
    safety_checker=None
)

# Load LCM-LoRA for fast inference
pipe.load_lora_weights("latent-consistency/lcm-lora-sdv1-5")
pipe.scheduler = LCMScheduler.from_config(pipe.scheduler.config)
pipe = pipe.to("cpu")

# Generate
image = pipe(
    prompt=positive_prompt,
    negative_prompt=negative_prompt,
    num_inference_steps=4,
    guidance_scale=1.0,
    width=1024,
    height=1024
).images[0]
```

### Image Post-Processing
```python
from PIL import Image, ImageEnhance, ImageOps

def process_for_screen_printing(image, threshold=128):
    # Convert to grayscale
    gray = image.convert("L")
    
    # Boost contrast
    enhanced = ImageEnhance.Contrast(gray).enhance(1.5)
    
    # Auto-level
    auto = ImageOps.autocontrast(enhanced)
    
    # Hard threshold to pure B&W
    bw = auto.point(lambda x: 255 if x >= threshold else 0, mode="1")
    
    return bw

# Save with DPI metadata
bw.save("output.png", "PNG", optimize=True, dpi=(300, 300))
```

## Acceptance Criteria

The completed tool must:

1. ✅ Run from command line with simple syntax: `python screen_print_designer.py "description" --style hardcore`
2. ✅ Use Claude API to enhance prompts when ANTHROPIC_API_KEY is set
3. ✅ Generate images on CPU in 15-60 seconds using LCM models
4. ✅ Produce pure black and white (no grays) PNG output
5. ✅ Support three style presets: celtic, hardcore, combined
6. ✅ Allow skipping Claude with --skip-claude flag
7. ✅ Include helpful error messages and setup instructions
8. ✅ Save high-resolution PNGs suitable for screen printing (300 DPI)
9. ✅ Have clear progress indicators during generation
10. ✅ Include comprehensive README with examples

## Testing Checklist

After building, test:

- [ ] `python screen_print_designer.py setup` - Verify installation
- [ ] `python screen_print_designer.py "test design" --skip-claude` - Basic generation without API
- [ ] `python screen_print_designer.py "aggressive dog" --style hardcore` - With Claude enhancement
- [ ] `python screen_print_designer.py "celtic cross" --style celtic -o cross.png` - Different style
- [ ] Check output PNG is pure black/white (no grays)
- [ ] Verify output file has 300 DPI metadata
- [ ] Test error handling with invalid style name
- [ ] Test with missing ANTHROPIC_API_KEY

## Example Usage Commands to Include in README

```bash
# Basic hardcore style
python screen_print_designer.py "aggressive pit bull"

# Celtic ornamental
python screen_print_designer.py "wolf with celtic knotwork" --style celtic

# Combined style with custom output
python screen_print_designer.py "skull" --style combined -o skull_print.png

# Adjust threshold for more/less black
python screen_print_designer.py "serpent" --threshold 100  # More black
python screen_print_designer.py "serpent" --threshold 150  # More white

# Skip Claude (faster, simpler prompts)
python screen_print_designer.py "crossed hammers" --skip-claude

# Large print size
python screen_print_designer.py "banner design" --size 1536 --print-inches 14
```

## Important Notes

- Models download automatically on first run (~4GB download)
- First generation takes longer (model loading + download)
- Subsequent generations are faster (models cached)
- CPU generation is slower than GPU but fully functional
- Output images are suitable for vectorization in Illustrator/Inkscape
- Pure black/white output is required for screen printing

## Build Order Recommendation

1. Create project structure and config.py
2. Build ImageProcessor class (simplest, no external APIs)
3. Build ImageGenerator class (test with basic prompts)
4. Build ClaudePromptEnhancer class (requires API key)
5. Build CLI commands with Typer
6. Add error handling and progress indicators
7. Write README.md
8. Test all functionality
9. Polish error messages and help text

## Success Criteria

When complete, a user should be able to:
1. Clone the repo
2. Run `pip install -r requirements.txt`
3. Set `export ANTHROPIC_API_KEY="their-key"`
4. Run `python screen_print_designer.py "aggressive pit bull"`
5. Get a high-quality black and white PNG in 15-60 seconds

The tool should feel polished, professional, and easy to use even for non-technical users.
