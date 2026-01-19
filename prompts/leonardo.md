# Leonardo.ai Lucid Origin Prompt Reference

A comprehensive guide to creating optimal prompts for Leonardo.ai's Lucid Origin model.

---

## Table of Contents

1. [Model Overview](#model-overview)
2. [Prompt Basics](#prompt-basics)
3. [Prompt Structure](#prompt-structure)
4. [Style-Specific Prompting](#style-specific-prompting)
5. [Negative Prompts](#negative-prompts)
6. [Generation Modes & Settings](#generation-modes--settings)
7. [Style Presets](#style-presets)
8. [API Parameters](#api-parameters)
9. [Advanced Techniques](#advanced-techniques)
10. [Trading Card Game Art](#trading-card-game-art)
11. [Example Prompts](#example-prompts)
12. [Common Mistakes to Avoid](#common-mistakes-to-avoid)
13. [Quick Reference Tables](#quick-reference-tables)

---

## Model Overview

### What is Lucid Origin?

Lucid Origin is Leonardo.ai's flagship proprietary image generation model, developed by researchers combining machine learning expertise with visual arts backgrounds. It serves as the default model on the Leonardo.ai platform.

**Model ID:** `7b592283-e8a7-4c5a-9ba6-5d18c31f258b9`

### Core Strengths

| Feature                | Description                                             |
| ---------------------- | ------------------------------------------------------- |
| **Aesthetic Fidelity** | Fine-tuned to prioritize visual beauty out of the box   |
| **Prompt Adherence**   | Precisely follows prompts with minimal guesswork        |
| **Style Versatility**  | Adapts from hyper-realism to hand-drawn aesthetics      |
| **Text Rendering**     | Accurate text generation for graphic design             |
| **Full HD Output**     | Native Full HD resolution with crystal-clear details    |
| **Vibrant Colors**     | Bolder, richer colors with striking visual depth        |
| **Diversity**          | Broader range of characters, cultures, and perspectives |

### Best Use Cases

- Concept art and ideation
- Cinematic and photographic imagery
- Mood boards and social media visuals
- Aesthetic keyframes for video
- Product mockups
- Graphic design with text
- Brand layouts

### Limitations

- Can be too detail-heavy, adding intricate textures where cleaner looks are desired
- May struggle with highly complex, multi-subject prompts
- Less semantic understanding than logic-focused models
- Default polished aesthetic may require explicit prompts for grittier styles

---

## Prompt Basics

### Key Principle: Simplicity Works

You don't need to be a prompt engineer to achieve beautiful results with Lucid Origin. Short, simple prompts work well, but adding aesthetic cues enhances output.

### Formatting Rules

- **Clarity is key**: The AI can understand both single words and full sentences
- **Use commas**: Separate distinct concepts with commas for better parsing
- **Order matters**: Place the most crucial aspect at the beginning of your prompt
- **Be specific**: Precise terms yield better results than vague descriptions

### Basic Examples

**Simple prompt:**

```
A warrior in golden armor
```

**Enhanced prompt:**

```
A warrior in golden armor, dramatic side lighting, oil painting style, heroic pose
```

---

## Prompt Structure

### Recommended Formula

```
[Subject] + [Style/Medium] + [Color/Lighting] + [Composition] + [Additional Details]
```

### The Six Pillars of Effective Prompts

| Element      | Description                  | Example                    |
| ------------ | ---------------------------- | -------------------------- |
| **Subject**  | Clear, specific focal point  | "A lone samurai"           |
| **Setting**  | Environment or context       | "in a misty bamboo forest" |
| **Style**    | Artistic medium or aesthetic | "oil painting style"       |
| **Lighting** | How the scene is illuminated | "dramatic side lighting"   |
| **Mood**     | Emotional tone               | "melancholic atmosphere"   |
| **Details**  | Technical specifications     | "highly detailed, 4K"      |

### Full Structure Example

```
A lone samurai standing in a misty bamboo forest, oil painting style, dramatic side lighting, melancholic atmosphere, highly detailed
```

---

## Style-Specific Prompting

### Photorealism

Lucid Origin understands cinematic language exceptionally well.

**Key elements to include:**

- Lighting conditions (golden hour, blue hour, studio lighting)
- Lens specifications (35mm, 85mm portrait lens)
- Mood descriptors (intimate, dramatic, serene)
- Camera references (shallow depth of field, bokeh)

**Example:**

```
Rainy street at blue hour, soft neon reflections, shallow depth of field, 35mm look, subtle grain, candid subject mid-stride
```

### Graphic Design & Text

Use clear typographic directives for text-heavy designs.

**Key elements to include:**

- Typography style (sans serif, bold headline)
- Layout instructions (centered, grid-based)
- Color palette (high contrast, minimal)
- Design feel (vector, clean, modern)

**Example:**

```
Bold flat poster, high contrast teal-orange palette, centered headline 'LUCID/ORIGIN', clean sans-serif, grid-based layout, negative space, vector feel
```

### Illustration

Specify medium, color schemes, and composition cues.

**Key elements to include:**

- Medium (gouache, cel-shaded, vector, watercolor)
- Color scheme (warm palette, monochromatic)
- Composition hints (dynamic angle, rule of thirds)
- Style reference (concept art, storybook illustration)

**Example:**

```
Fantasy knight, gouache painting style, warm earth tones, dynamic composition, concept art, detailed armor design
```

### Concept Art

**Example:**

```
Exploratory sci-fi rover on crimson dunes, painterly brushwork, dramatic scale, hero light from left, atmospheric haze
```

### Video Start Frames

Include motion and scene continuity hints.

**Key elements to include:**

- Shot type (medium shot, wide shot)
- Subject orientation (character facing left)
- Lighting consistency (continuous lighting)
- Movement hints (mid-action, walking)

**Example:**

```
Warrior walking through forest, medium shot, character facing right, continuous natural lighting, cinematic framing
```

---

## Negative Prompts

### What Are Negative Prompts?

Negative prompts specify what you do NOT want in the generated image. They're crucial for refining output and eliminating unwanted elements.

### Common Negative Prompts

| Category               | Negative Prompts                                                      |
| ---------------------- | --------------------------------------------------------------------- |
| **Quality Issues**     | blurry, low resolution, pixelated, grainy, noisy                      |
| **Anatomy Issues**     | deformed hands, extra fingers, weird teeth, two heads, distorted face |
| **Unwanted Elements**  | text, watermark, logo, signature, borders                             |
| **Style Issues**       | oversaturated, overexposed, underexposed                              |
| **Composition Issues** | cropped, cut off, bad framing                                         |

### Effective Negative Prompt Strategies

**Be Specific:**
Instead of "bad quality," use precise terms:

```
Negative: blurry, low resolution, jpeg artifacts, pixelated
```

**Use Related Terms:**
Strengthen avoidance by using strings of related terms:

```
Negative: deformed hands, unnatural fingers, disfigured palms, incorrect hand anatomy
```

**Keep It Concise:**
Too many modifiers can confuse the AI:

```
Good: blurry, watermark, extra limbs, text
Bad: slightly blurry images that look unprofessional with any kind of watermark or logo and extra body parts or limbs that shouldn't be there...
```

### Model Compatibility

| Mode                | Negative Prompt Support       |
| ------------------- | ----------------------------- |
| Alchemy V2 Models   | Full support                  |
| Image Gen V2        | Full support with all presets |
| PhotoReal V2 Legacy | Not supported                 |

### Alternative Approach

If negative prompts don't work:

1. Try changing models
2. Adjust aspect ratio
3. Use different Alchemy style
4. Use Canvas to manually remove unwanted elements

---

## Generation Modes & Settings

### Generation Modes

| Mode        | Speed       | Quality | Best For                                  |
| ----------- | ----------- | ------- | ----------------------------------------- |
| **Fast**    | ~5 seconds  | Good    | Quick iterations, testing prompts         |
| **Quality** | ~12 seconds | Better  | Final renders with custom upscale control |
| **Ultra**   | ~20 seconds | Best    | Highest quality, preset upscale settings  |

### Fast Mode Tips

- Helps avoid over-detailing
- Good for rapid concept exploration
- Lower credit cost
- Can upscale results afterward

### Ultra Mode

- Specially fine-tuned for best results
- Cannot adjust upscale settings
- Ideal for final production images
- Higher credit cost

### Recommended Settings for Lucid Origin

| Setting          | Recommended Value                            |
| ---------------- | -------------------------------------------- |
| Resolution       | 1440 x 1440 (1.44 megapixels)                |
| Generation Steps | Up to 15                                     |
| Guidance Scale   | 7 (default)                                  |
| Mode             | Fast for iteration, Quality/Ultra for finals |

### Handling Over-Detailing

If Lucid Origin adds too much texture or noise:

1. Switch to Fast mode
2. For grittier looks, append film-style prompts:
   - "film grain"
   - "analog photography"
   - "vintage film stock"

---

## Style Presets

### Available Presets (styleUUID)

Lucid Origin supports these built-in style presets:

| Preset            | Description                                    |
| ----------------- | ---------------------------------------------- |
| **Bokeh**         | Soft background blur, shallow depth of field   |
| **Cinematic**     | Film-like quality, dramatic lighting           |
| **Creative**      | Artistic interpretation, experimental          |
| **Dynamic**       | High energy, movement, action                  |
| **Fashion**       | Editorial, stylish, trend-focused              |
| **Film**          | Classic film stock aesthetic                   |
| **Food**          | Appetizing, warm lighting for food photography |
| **HDR**           | High dynamic range, vivid colors               |
| **Long Exposure** | Motion blur, light trails                      |
| **Macro**         | Close-up detail, shallow focus                 |
| **Minimalist**    | Clean, simple, uncluttered                     |
| **Monochrome**    | Black and white, grayscale                     |
| **Moody**         | Atmospheric, emotional, dramatic               |
| **Neutral**       | Balanced, natural, understated                 |
| **Portrait**      | Optimized for faces and people                 |
| **Retro**         | Vintage, nostalgic aesthetic                   |
| **Stock Photo**   | Commercial, professional look                  |
| **Unprocessed**   | Raw, natural, minimal processing               |
| **Vibrant**       | Saturated colors, high energy                  |

### Using Presets via API

```json
{
  "styleUUID": "cinematic",
  "prompt": "Your prompt here"
}
```

---

## API Parameters

### Core Parameters

| Parameter    | Type    | Description                                              |
| ------------ | ------- | -------------------------------------------------------- |
| `prompt`     | string  | Required. Text description of desired image              |
| `modelId`    | string  | `7b592283-e8a7-4c5a-9ba6-5d18c31f258b9` for Lucid Origin |
| `width`      | integer | Image width in pixels                                    |
| `height`     | integer | Image height in pixels                                   |
| `num_images` | integer | Number of images to generate                             |

### Enhancement Parameters

| Parameter                  | Type    | Description                           |
| -------------------------- | ------- | ------------------------------------- |
| `alchemy`                  | boolean | Enable Alchemy pipeline enhancement   |
| `ultra`                    | boolean | Enable Ultra mode for highest quality |
| `enhancePrompt`            | boolean | Toggle AI prompt enhancement          |
| `enhancePromptInstruction` | string  | Custom instructions for AI editing    |

### Contrast Settings

| Value | Effect           |
| ----- | ---------------- |
| `1.0` | Lowest contrast  |
| `3.0` | Low              |
| `3.5` | Medium           |
| `4.0` | High             |
| `4.5` | Highest contrast |

Accepted values: `[1.0, 1.3, 1.8, 2.5, 3, 3.5, 4, 4.5]`

### API Endpoint

```
POST https://cloud.leonardo.ai/api/rest/v1/generations
```

### Example API Request

```json
{
  "modelId": "7b592283-e8a7-4c5a-9ba6-5d18c31f258b9",
  "prompt": "A majestic dragon perched on a mountain peak, cinematic lighting, concept art style",
  "width": 1440,
  "height": 1440,
  "num_images": 4,
  "alchemy": true,
  "contrast": 3.5,
  "styleUUID": "cinematic"
}
```

### Seed Parameter

- Maximum value: `2147483638`
- Use same seed + prompt for reproducible results
- Useful for iterating on successful generations

---

## Advanced Techniques

### Alchemy Enhancement

Alchemy is a pipeline that improves Leonardo's ability to interpret prompts.

**Features:**

- Processes longer, more complex prompts
- Enables advanced prompt syntax
- Higher output resolution (1.75x with v2)
- Better overall image quality

### Advanced Prompt Syntax (with Alchemy)

**Round Brackets ()**: Amplify AI attention to enclosed words

```
A (majestic) dragon on a mountain
```

**Square Brackets []**: Decrease AI attention to enclosed words

```
A dragon on a [small] mountain
```

### Alchemy Resonance (Guidance Scale)

Controls detail level and prompt adherence.

| Value  | Effect                                   |
| ------ | ---------------------------------------- |
| 7      | Default, recommended for most cases      |
| 13-15  | Good balance of detail and coherence     |
| Higher | More detail, but potentially busy images |

**Note:** If not using Alchemy, guidance scale is limited to 1-20.

### Smooth Mode

- Enhances image coherence
- Improves hands and faces
- Best for airbrushed and vector styles
- Helps tame chaotic visuals
- Costs 8 additional credits

### RAW Mode

For longer, more complex prompts where the model might "meander":

- Provides stronger guidance
- Delivers sharper renders
- Only available with Alchemy

### Prompt Enhancement Tools

Leonardo.ai offers built-in tools:

- **Improve Your Prompt**: AI-assisted prompt refinement
- **Edit with AI**: Elevate simple prompts quickly

---

## Trading Card Game Art

### Recommended Approach for TCG Art

Lucid Origin excels at stylized concept art, making it ideal for trading card game artwork.

### Character Card Prompts

**Template:**

```
[Character description], [pose/action], [art style], [lighting], [background], trading card game art style, detailed, vibrant colors
```

**Example:**

```
Fierce elven warrior wielding twin blades, dynamic battle pose, digital painting style, dramatic rim lighting, mystical forest background, trading card game art style, highly detailed, vibrant colors
```

### Spell/Ability Card Prompts

**Template:**

```
[Magical effect/action], [visual style], [color scheme], [atmosphere], spell card illustration, dynamic composition
```

**Example:**

```
Swirling vortex of arcane energy, ethereal blue and purple flames, digital painting, dramatic lighting, magical atmosphere, spell card illustration, dynamic composition
```

### Creature Card Prompts

**Template:**

```
[Creature description], [pose], [environment], [art style], creature design, game art, detailed
```

**Example:**

```
Ancient stone golem awakening from slumber, imposing stance, ruined temple setting, concept art style, warm golden lighting, creature design, trading card game art, highly detailed
```

### Style Keywords for TCG Art

| Style                | Keywords                                     |
| -------------------- | -------------------------------------------- |
| **Digital Painting** | digital painting, concept art, painterly     |
| **Stylized**         | stylized, semi-realistic, animation-inspired |
| **Epic/Heroic**      | epic composition, hero lighting, dramatic    |
| **Fantasy**          | mystical, magical, ethereal, arcane          |
| **Dark/Gothic**      | dark fantasy, ominous, shadowy               |

### Negative Prompts for TCG Art

```
blurry, low quality, text, watermark, signature, frame, border, cropped, bad anatomy, extra limbs, deformed
```

---

## Example Prompts

### Photorealistic Portrait

```
Professional headshot of a confident businesswoman, soft studio lighting, neutral background, shot with 85mm portrait lens, shallow depth of field, corporate photography style
```

### Fantasy Landscape

```
Ancient elven city built into a mountainside, golden hour lighting, mist in the valley below, concept art style, highly detailed architecture, epic scale, atmospheric perspective
```

### Sci-Fi Scene

```
Cyberpunk street market at night, neon signs reflecting on wet pavement, dense crowd of diverse characters, cinematic lighting, blade runner aesthetic, detailed environment
```

### Product Mockup

```
Minimalist smartphone on marble surface, soft diffused lighting, clean white background, commercial photography, premium feel, sharp focus
```

### Character Concept

```
Steampunk inventor character, Victorian-era clothing with brass mechanical arm, warm workshop lighting, character design sheet, multiple angles, concept art style
```

### Abstract Art

```
Fluid abstract composition, deep blues and gold metallics, organic flowing shapes, contemporary art style, high contrast, museum quality
```

### Anime Style

```
Anime warrior princess in ornate armor, cherry blossom petals falling, soft pink lighting, anime illustration style, detailed character design, vibrant colors
```

---

## Common Mistakes to Avoid

| Mistake                    | Problem                     | Solution                                   |
| -------------------------- | --------------------------- | ------------------------------------------ |
| **Vague prompts**          | Generic results             | Be specific about subject, style, lighting |
| **Overly complex prompts** | Confusing, cluttered output | Focus on 5-7 key elements                  |
| **Conflicting styles**     | Incoherent images           | Choose 1-2 complementary styles            |
| **No focal point**         | Unclear composition         | Clearly specify the main subject           |
| **Ignoring lighting**      | Flat, uninteresting images  | Always describe lighting conditions        |
| **Too many subjects**      | Confused composition        | Limit to 1-2 main subjects                 |
| **Expecting grittiness**   | Over-polished results       | Explicitly add film grain, analog terms    |
| **Vague negatives**        | Ineffective exclusions      | Use specific terms in negative prompts     |

### Pro Tips

1. **Start simple**: Begin with basic prompts, add details incrementally
2. **Study the community**: Browse Leonardo.ai's community feed for effective prompts
3. **Use preset styles**: Leverage built-in presets for consistent results
4. **Iterate with seeds**: Use the same seed to refine promising results
5. **Fast mode for testing**: Use Fast mode for rapid iteration, then switch to Quality/Ultra
6. **Front-load importance**: Put the most critical elements at the beginning
7. **Experiment with contrast**: Different contrast levels yield significantly different outputs
8. **Use enhancement tools**: Leverage "Improve Your Prompt" for quick refinements

---

## Quick Reference Tables

### Essential Parameters

| Parameter  | Purpose          | Recommended                    |
| ---------- | ---------------- | ------------------------------ |
| Resolution | Image size       | 1440 x 1440                    |
| Contrast   | Dynamic range    | 3.5 (medium)                   |
| Guidance   | Prompt adherence | 7                              |
| Mode       | Quality level    | Fast (iterate) / Ultra (final) |

### Style Keywords by Genre

| Genre         | Keywords                                      |
| ------------- | --------------------------------------------- |
| **Cinematic** | cinematic, film still, movie scene, dramatic  |
| **Portrait**  | portrait, headshot, close-up, studio lighting |
| **Fantasy**   | mystical, magical, ethereal, epic, legendary  |
| **Sci-Fi**    | futuristic, cyberpunk, neon, holographic      |
| **Nature**    | natural, organic, wilderness, landscape       |
| **Abstract**  | abstract, geometric, fluid, minimalist        |

### Lighting Keywords

| Type         | Keywords                                          |
| ------------ | ------------------------------------------------- |
| **Natural**  | golden hour, blue hour, overcast, dappled light   |
| **Studio**   | softbox, rim light, key light, diffused           |
| **Dramatic** | chiaroscuro, high contrast, spotlight, silhouette |
| **Ambient**  | soft ambient, atmospheric, volumetric, hazy       |
| **Neon**     | neon glow, LED, cyberpunk lighting                |

### Resolution Presets

| Name      | Dimensions  | Aspect Ratio      |
| --------- | ----------- | ----------------- |
| Square    | 1024 x 1024 | 1:1               |
| Landscape | 1920 x 1080 | 16:9              |
| Portrait  | 1080 x 1920 | 9:16              |
| Wide      | 1440 x 1440 | 1:1 (recommended) |
| Full HD   | 1920 x 1080 | 16:9              |

---

## Sources

- [Leonardo.ai - Lucid Origin Landing Page](https://leonardo.ai/lucid-origin/)
- [Leonardo.ai - Introducing Lucid Origin](https://leonardo.ai/news/lucid-origin-ai-image-model/)
- [Leonardo.ai Help Center - Lucid Origin](https://intercom.help/leonardo-ai/en/articles/11890238-lucid-origin)
- [Leonardo.ai Docs - Generate Images Using Lucid Origin](https://docs.leonardo.ai/docs/generate-images-using-lucid-origin)
- [Leonardo.ai Help Center - Prompting Tips & Tricks](https://intercom.help/leonardo-ai/en/articles/8067671-prompting-tips-tricks)
- [Leonardo.ai - How to Write Effective AI Image Prompts](https://leonardo.ai/news/ai-image-prompts/)
- [Leonardo.ai - AI Art Styles Guide](https://leonardo.ai/news/ai-art-styles/)
- [Leonardo.ai Help Center - Using Alchemy](https://intercom.help/leonardo-ai/en/articles/8122230-using-alchemy)
- [Leonardo.ai Docs - Generate Images Using Alchemy](https://docs.leonardo.ai/docs/generate-images-using-alchemy)
- [Leonardo.ai Help Center - Ultra Mode](https://intercom.help/leonardo-ai/en/articles/9794934-ultra-mode)
- [Leonardo.ai Docs - API FAQ](https://docs.leonardo.ai/docs/api-faq)
- [Leonardo.ai Docs - Commonly Used API Values](https://docs.leonardo.ai/docs/commonly-used-api-values)
- [Leonardo.ai - AI Image Models Guide](https://leonardo.ai/news/ai-image-models/)
- [AI Hustle Sage - Leonardo AI Negative Prompt List](https://aihustlesage.com/ai-art/leonardo-ai-negative-prompt-list)
- [AIarty - Leonardo AI Prompts Guide](https://www.aiarty.com/ai-image-generator/leonardo-ai-prompts.htm)
