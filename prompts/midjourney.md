# MidJourney Prompt Reference

A comprehensive guide to MidJourney parameters and prompt options.

---

## Table of Contents

1. [Prompt Basics](#prompt-basics)
2. [Core Parameters](#core-parameters)
3. [Image Quality & Style](#image-quality--style)
4. [Reference Systems](#reference-systems)
5. [Image Prompts](#image-prompts)
6. [Multi-Prompts & Weights](#multi-prompts--weights)
7. [Model Versions](#model-versions)
8. [Niji Mode (Anime)](#niji-mode-anime)
9. [Generation Modes](#generation-modes)
10. [Video Generation](#video-generation)
11. [Quick Reference Tables](#quick-reference-tables)

---

## Prompt Basics

### Formatting Rules

- Parameters go at the **end** of your prompt, after the descriptive text
- Add a **space** between your prompt and the parameter dashes
- **No punctuation** in parameters (no commas, periods)
- Parameter order doesn't matter

### Basic Structure

```
[description of what you want] --parameter1 value --parameter2 value
```

### Example

```
A futuristic city at sunset with flying cars --ar 16:9 --v 7 --stylize 500
```

---

## Core Parameters

### Aspect Ratio (`--ar` or `--aspect`)

Controls the width-to-height ratio of generated images.

| Value       | Use Case                       |
| ----------- | ------------------------------ |
| `--ar 1:1`  | Square (default)               |
| `--ar 16:9` | Widescreen, YouTube thumbnails |
| `--ar 9:16` | Vertical, mobile, stories      |
| `--ar 4:3`  | Traditional photo              |
| `--ar 3:2`  | Classic 35mm film              |
| `--ar 21:9` | Ultrawide, cinematic           |

**Notes:**

- V5+ supports any aspect ratio
- Ratios greater than 2:1 may produce unpredictable results
- Maximum ratio is approximately 3:1

### Quality (`--q` or `--quality`)

Controls rendering time and detail level.

| Value      | Effect                        |
| ---------- | ----------------------------- |
| `--q 0.25` | Rough, fastest (1/4 GPU time) |
| `--q 0.5`  | Less detailed (1/2 GPU time)  |
| `--q 1`    | Standard quality (default)    |

**Note:** Quality does not affect resolution, only detail rendering time.

### Seed (`--seed`)

Sets the starting point for image generation. Using the same seed with the same prompt produces similar results.

```
--seed 12345
```

**Use cases:**

- Iterate on a specific image while changing other parameters
- Create variations with consistent composition
- Reproduce results

### Stop (`--stop`)

Ends generation at a specified percentage (10-100).

```
--stop 80
```

**Effect:** Earlier stops create softer, more abstract/blurry results.

### Repeat (`--r` or `--repeat`)

Runs the same prompt multiple times.

| Subscription | Max Value |
| ------------ | --------- |
| Basic        | 2-4       |
| Standard     | 10        |
| Pro/Mega     | 40        |

```
--r 4
```

### Tile (`--tile`)

Generates seamless, tileable patterns for textures, wallpapers, and fabrics.

```
A geometric pattern with blue and gold --tile
```

**Note:** No value needed; presence activates tiling.

### No (`--no`)

Excludes elements from the generation.

```
--no text, watermark, borders
```

Equivalent to using a `-0.5` weight on the excluded terms.

---

## Image Quality & Style

### Stylize (`--s` or `--stylize`)

Controls how strongly MidJourney's artistic style is applied.

| Value      | Effect                                             |
| ---------- | -------------------------------------------------- |
| `--s 0`    | Minimal artistic interpretation, closest to prompt |
| `--s 50`   | Low stylization                                    |
| `--s 100`  | Default                                            |
| `--s 250`  | Medium stylization                                 |
| `--s 500`  | High artistic interpretation                       |
| `--s 750`  | Very high                                          |
| `--s 1000` | Maximum artistic liberty                           |

**Range:** 0-1000 (default: 100)

### Chaos (`--c` or `--chaos`)

Controls variety and unpredictability in the image grid.

| Value     | Effect                      |
| --------- | --------------------------- |
| `--c 0`   | Default, consistent results |
| `--c 25`  | Slight variation            |
| `--c 50`  | Moderate variety            |
| `--c 75`  | High variety                |
| `--c 100` | Maximum unpredictability    |

**Range:** 0-100 (default: 0)

### Weird (`--w` or `--weird`)

Introduces unusual, quirky, experimental qualities.

| Value      | Effect            |
| ---------- | ----------------- |
| `--w 0`    | Normal (default)  |
| `--w 250`  | Slightly unusual  |
| `--w 1000` | Quite strange     |
| `--w 3000` | Maximum weirdness |

**Range:** 0-3000 (default: 0)

### Raw (`--raw`)

Reduces MidJourney's default stylistic alterations for more literal interpretation.

```
A portrait of a woman --raw
```

**Note:** No value needed; acts as a toggle.

---

## Reference Systems

### Style Reference (`--sref`)

Matches the look, feel, and aesthetic of a reference image.

```
A mountain landscape --sref https://example.com/style-image.jpg
```

**Multiple references:**

```
--sref https://url1.jpg https://url2.jpg
```

**Random style:**

```
--sref random
```

#### Style Weight (`--sw`)

Controls strength of style reference influence.

| Value       | Effect            |
| ----------- | ----------------- |
| `--sw 0`    | Minimal influence |
| `--sw 100`  | Default           |
| `--sw 1000` | Maximum influence |

**Range:** 0-1000 (default: 100)

### Character Reference (`--cref`)

Maintains character consistency across multiple images.

```
A warrior in battle --cref https://example.com/character.jpg
```

#### Character Weight (`--cw`)

Controls what aspects of the character to preserve.

| Value      | Effect                                |
| ---------- | ------------------------------------- |
| `--cw 0`   | Face only (new outfits allowed)       |
| `--cw 100` | Full character (face, hair, clothing) |

**Range:** 0-100 (default: 100)

**Tips:**

- Works best with MidJourney-generated character images
- Real people won't be exactly replicated
- Combine with `--sref` for character + style consistency

### Omni Reference (`--oref`)

V7 feature for consistent characters or objects across prompts.

```
--oref https://example.com/reference.jpg
```

### Combining References

```
astronaut in action scene --cref [character-url] --cw 80 --sref [style-url] --sw 60
```

- `--cref` controls the subject ("who")
- `--sref` controls the aesthetic ("how")

---

## Image Prompts

### Basic Image Prompt

Place image URLs at the **beginning** of your prompt.

```
https://example.com/image.jpg A futuristic version of this building --ar 16:9
```

**Rules:**

- Single image prompt requires text prompt
- Multiple image prompts don't require text
- Supported formats: `.png`, `.gif`, `.webp`, `.jpg`, `.jpeg`

### Image Weight (`--iw`)

Controls how much the image prompt influences the result.

| Value    | Effect                       |
| -------- | ---------------------------- |
| `--iw 0` | Minimal image influence      |
| `--iw 1` | Default balance              |
| `--iw 2` | Strong image influence       |
| `--iw 3` | Maximum image influence (V6) |

**Range:** 0-3 (V6), supports decimals like `--iw 0.5`

### Blending Images

Upload 2-5 images without text to blend them:

```
https://url1.jpg https://url2.jpg https://url3.jpg
```

Or use the `/blend` command in Discord.

---

## Multi-Prompts & Weights

### Separating Concepts

Use double colon `::` to separate distinct concepts.

```
space:: ship
```

**Formatting:** No space before `::`, one space after.

### Adding Weights

Add numbers after `::` to control importance.

```
space::2 ship::1
```

This makes "space" twice as important as "ship."

### Negative Weights

Use negative values to reduce elements (total must be positive).

```
still life painting:: fruit::-0.5
```

**Note:** `--no item` is equivalent to `item::-0.5`

### Image URL Weights

```
https://url-a.jpg::1 https://url-b.jpg::3
```

URL B will have 3x the influence of URL A.

**V7 Note:** Multi-prompting not yet supported in V7; use `--iw` instead.

---

## Model Versions

### Version Parameter (`--v` or `--version`)

```
--v 7
--v 6
--v 5.2
```

### Available Versions

| Version | Release       | Notes                         |
| ------- | ------------- | ----------------------------- |
| V7      | April 2025    | Current default, best quality |
| V6      | December 2023 | Strong text rendering         |
| V5.2    | June 2023     | Good general purpose          |
| V5.1    | May 2023      |                               |
| V5      | March 2023    |                               |

### V7 Features

- Personalization enabled by default
- Better hands, bodies, and coherence
- Improved prompt understanding
- Draft mode for rapid prototyping
- Omni Reference (`--oref`)
- Enhanced Style Reference (`--sref`)

### Draft Mode (`--draft`)

V7 feature for rapid prototyping.

```
A concept car design --draft
```

- 10x faster generation
- Half the GPU cost
- Slightly reduced quality

---

## Niji Mode (Anime)

### Activating Niji

```
--niji 7
--niji 6
```

Or use `/settings` and select Niji model.

### Niji Versions

| Version | Release      | Notes                  |
| ------- | ------------ | ---------------------- |
| Niji 7  | January 2026 | Best coherency         |
| Niji 6  | June 2024    | Improved Japanese text |
| Niji 5  | April 2023   | Style variants         |

### Niji 5 Style Variants

```
--niji 5 --style expressive
--niji 5 --style cute
--niji 5 --style scenic
```

### Personalization for Niji

Rate 200+ images on midjourney.com/rank-niji, then use:

```
anime character --niji 7 --p
```

---

## Generation Modes

### Speed Modes

| Mode  | Command  | Speed     | Cost        |
| ----- | -------- | --------- | ----------- |
| Turbo | `/turbo` | 4x faster | 2x GPU time |
| Fast  | `/fast`  | Standard  | Standard    |
| Relax | `/relax` | Slower    | Unlimited\* |

\*Relax mode available for Standard, Pro, and Mega plans.

### Personalization (`--p` or `--personalize`)

Applies your personal aesthetic preferences.

```
A forest landscape --p
```

**Requirements:**

- Rate ~200 images at midjourney.com/rank
- More ratings = better personalization
- V7 has personalization on by default

---

## Video Generation

### Creating Videos

Videos are generated from the web interface, not Discord.

### Video Parameters

| Parameter       | Effect                          |
| --------------- | ------------------------------- |
| `--motion low`  | Subtle movement, ambient scenes |
| `--motion high` | Dynamic movement, action scenes |
| `--raw`         | Reduces artistic style          |
| `--loop`        | Creates looping video           |
| `--end`         | Specifies end frame             |

### Duration

- Initial generation: 5 seconds
- Extendable in 4-second increments
- Maximum length: 21 seconds
- Frame rate: 24 fps
- No audio included

### Extension Options

- **Auto Extension:** Uses original prompt
- **Manual Extension:** Modify prompt before extending

---

## Quick Reference Tables

### Most Common Parameters

| Parameter        | Shorthand | Range        | Default |
| ---------------- | --------- | ------------ | ------- |
| Aspect Ratio     | `--ar`    | Any ratio    | 1:1     |
| Stylize          | `--s`     | 0-1000       | 100     |
| Chaos            | `--c`     | 0-100        | 0       |
| Quality          | `--q`     | 0.25, 0.5, 1 | 1       |
| Weird            | `--w`     | 0-3000       | 0       |
| Image Weight     | `--iw`    | 0-3          | 1       |
| Style Weight     | `--sw`    | 0-1000       | 100     |
| Character Weight | `--cw`    | 0-100        | 100     |
| Seed             | `--seed`  | Any integer  | Random  |
| Stop             | `--stop`  | 10-100       | 100     |

### Reference Parameters

| Parameter      | Purpose                        |
| -------------- | ------------------------------ |
| `--sref [url]` | Match artistic style           |
| `--cref [url]` | Maintain character consistency |
| `--oref [url]` | Omni reference (V7)            |
| `--iw`         | Image prompt influence         |

### Toggle Parameters (No Value)

| Parameter | Effect                         |
| --------- | ------------------------------ |
| `--raw`   | Reduce artistic interpretation |
| `--tile`  | Create seamless pattern        |
| `--draft` | Fast preview mode (V7)         |
| `--p`     | Apply personalization          |

### Example Prompts

**Cinematic landscape:**

```
Epic mountain vista at golden hour, dramatic clouds --ar 21:9 --v 7 --s 500
```

**Character concept:**

```
Fantasy warrior portrait --cref [url] --cw 100 --sref [style-url] --sw 200
```

**Seamless pattern:**

```
Art deco geometric pattern, gold and navy --tile --ar 1:1
```

**Experimental art:**

```
Abstract dream landscape --chaos 80 --weird 1500 --s 750
```

**Quick iteration:**

```
Product design concept, minimalist --draft --ar 4:3
```

---

## Best Practices for Stunning Images

### Prompt Structure Formula

A well-structured prompt follows this pattern:

```
[Subject] + [Setting/Environment] + [Style/Medium] + [Lighting] + [Mood/Atmosphere] + [Technical Details] + [Parameters]
```

**Example:**

```
A lone samurai standing in a misty bamboo forest, oil painting style, dramatic side lighting, melancholic atmosphere, highly detailed --ar 16:9 --v 7 --s 500
```

### The Five Pillars of Great Prompts

1. **Subject**: Clear, specific focal point
2. **Environment**: Where the scene takes place
3. **Style**: Artistic medium or aesthetic
4. **Lighting**: How the scene is illuminated
5. **Mood**: Emotional tone to convey

---

### Lighting Keywords

Lighting dramatically affects image quality and mood.

| Type            | Keywords                                           | Effect                   |
| --------------- | -------------------------------------------------- | ------------------------ |
| **Natural**     | golden hour, blue hour, overcast, dappled sunlight | Soft, authentic look     |
| **Studio**      | softbox, ring light, key light, fill light         | Professional, controlled |
| **Dramatic**    | Rembrandt lighting, chiaroscuro, rim lighting      | High contrast, moody     |
| **Atmospheric** | volumetric lighting, god rays, hazy                | Ethereal, cinematic      |
| **Neon**        | neon lighting, cyberpunk glow, fluorescent         | Modern, edgy             |
| **Candlelight** | warm glow, flickering light, intimate              | Cozy, romantic           |

**Rembrandt lighting**: Creates a triangular highlight under the subject's eye on the shadow side—dramatic and classic.

**Rim lighting**: Light source behind subject creates a glowing outline—angelic or dramatic effect.

---

### Camera & Photography Terms

Including photography terminology enhances realism.

#### Focal Lengths

| Range    | Name      | Effect                                       |
| -------- | --------- | -------------------------------------------- |
| 14-24mm  | Ultrawide | Expansive views, dramatic perspective        |
| 35-50mm  | Standard  | Natural, human-like field of view            |
| 85-135mm | Portrait  | Flattering for faces, background compression |
| 200mm+   | Telephoto | Extreme compression, subject isolation       |

#### Aperture & Depth of Field

| Term         | Effect                               |
| ------------ | ------------------------------------ |
| f/1.4, f/1.8 | Shallow depth of field, strong bokeh |
| f/2.8        | Moderate blur, subject isolation     |
| f/8-f/11     | Sharp throughout, landscape work     |
| bokeh        | Pleasing background blur             |
| tack sharp   | Everything in focus                  |

#### Camera References

Add specific camera models for photorealistic results:

- Sony a7R IV
- Canon EOS R5
- Hasselblad X2D
- Leica M11
- Fujifilm GFX 100S

**Example:**

```
Portrait of a woman, shot on Sony a7R IV, 85mm f/1.4, shallow depth of field, golden hour --ar 3:2 --v 7 --style raw
```

---

### Art Styles & Mediums

#### Traditional Mediums

| Medium           | Keywords                                     |
| ---------------- | -------------------------------------------- |
| **Oil painting** | oil on canvas, impasto, brushstrokes visible |
| **Watercolor**   | watercolour, wet on wet, bleeding colors     |
| **Pencil**       | graphite, pencil sketch, crosshatching       |
| **Charcoal**     | charcoal drawing, smudged, high contrast     |
| **Ink**          | ink wash, sumi-e, pen and ink                |
| **Pastel**       | soft pastel, chalk pastel, powdery texture   |

#### Digital & Modern

| Style                | Keywords                                  |
| -------------------- | ----------------------------------------- |
| **3D Render**        | octane render, unreal engine, ray tracing |
| **Vector**           | flat design, vector art, clean lines      |
| **Pixel Art**        | 8-bit, 16-bit, retro game style           |
| **Concept Art**      | character design, environment concept     |
| **Digital Painting** | digital art, Photoshop, detailed          |

#### Art Movements

- Impressionism, Post-Impressionism
- Art Nouveau, Art Deco
- Surrealism, Dadaism
- Baroque, Renaissance
- Minimalism, Brutalism
- Pop Art, Abstract Expressionism

---

### Color & Mood Keywords

#### Color Palettes

| Type              | Keywords                                 |
| ----------------- | ---------------------------------------- |
| **Warm**          | golden, amber, sunset colors, warm tones |
| **Cool**          | blue tones, teal, moonlit, cold          |
| **Pastel**        | soft colors, muted, gentle hues          |
| **Vibrant**       | saturated, bold colors, vivid            |
| **Muted**         | desaturated, subdued, earthy             |
| **Monochromatic** | single color, tonal, grayscale           |
| **Duotone**       | two-color, split toning                  |

#### Mood Descriptors

| Mood            | Keywords                         |
| --------------- | -------------------------------- |
| **Dramatic**    | intense, powerful, striking      |
| **Serene**      | peaceful, calm, tranquil         |
| **Mysterious**  | enigmatic, shadowy, intriguing   |
| **Whimsical**   | playful, fantastical, dreamlike  |
| **Melancholic** | somber, wistful, nostalgic       |
| **Ethereal**    | otherworldly, delicate, luminous |

---

### Cinematic Techniques

#### Film Director Styles

| Director               | Visual Style                          |
| ---------------------- | ------------------------------------- |
| **Wes Anderson**       | Symmetrical, pastel colors, whimsical |
| **Denis Villeneuve**   | Epic scale, muted colors, atmospheric |
| **Guillermo del Toro** | Gothic, dark fantasy, rich detail     |
| **Terrence Malick**    | Natural light, golden hour, poetic    |
| **David Fincher**      | Desaturated, dark, precise framing    |
| **Stanley Kubrick**    | Symmetry, one-point perspective, cold |

#### Film Stock References

| Stock              | Characteristics                  |
| ------------------ | -------------------------------- |
| **Kodak Portra**   | Warm skin tones, soft contrast   |
| **Kodak Ektar**    | Vivid colors, fine grain         |
| **Fuji Velvia**    | High saturation, punchy          |
| **Ilford HP5**     | Black and white, classic grain   |
| **CineStill 800T** | Tungsten balanced, halation glow |

**Example:**

```
Street scene at night, shot on CineStill 800T, neon signs, rain-slicked streets, cinematic --ar 21:9 --v 7
```

---

### Artist References

Reference artists to invoke specific styles:

#### Classical Masters

- Leonardo da Vinci, Michelangelo
- Rembrandt, Vermeer, Caravaggio
- Monet, Van Gogh, Klimt
- Frida Kahlo, Georgia O'Keeffe

#### Modern & Contemporary

- Banksy, Jean-Michel Basquiat
- Takashi Murakami, Yayoi Kusama
- Alex Grey, Android Jones
- Beeple, Simon Stålenhag

#### Illustrators & Concept Artists

- Frank Frazetta (fantasy)
- Moebius / Jean Giraud (sci-fi)
- Alphonse Mucha (Art Nouveau)
- Norman Rockwell (Americana)
- James Jean (contemporary)
- Craig Mullins (concept art)

#### Anime/Animation Studios

- Studio Ghibli
- Makoto Shinkai
- Satoshi Kon
- TRIGGER, ufotable

**Example:**

```
Enchanted forest with spirits, in the style of Studio Ghibli, soft lighting, magical atmosphere --ar 16:9 --niji 7
```

---

### Common Mistakes to Avoid

| Mistake                   | Problem                         | Solution                                          |
| ------------------------- | ------------------------------- | ------------------------------------------------- |
| **Vague prompts**         | Generic, unfocused results      | Be specific about subject, style, mood            |
| **Too complex**           | Confusing, cluttered output     | Keep under 40 words, focus on essentials          |
| **Conflicting styles**    | Messy, incoherent images        | Limit to 2-3 complementary styles                 |
| **Negative descriptions** | AI may include what you exclude | Describe what you want, use `--no` for exclusions |
| **No focal point**        | Unclear composition             | Specify the main subject clearly                  |
| **Overusing modifiers**   | Diluted impact                  | Choose impactful words carefully                  |
| **Ignoring aspect ratio** | Poor framing                    | Match `--ar` to intended use                      |

### Pro Tips

1. **Start simple, then refine**: Begin with a basic prompt, then add details incrementally

2. **Use the /describe command**: Upload an image to see how MidJourney interprets it—learn its vocabulary

3. **Experiment with synonyms**: "Gigantic" vs "huge" vs "enormous" can yield different results

4. **Specify quantities**: "Three cats" is more reliable than "cats"

5. **Front-load important elements**: The AI prioritizes earlier terms in your prompt

6. **Use remix mode**: Edit prompts while making variations for more control

7. **Save successful seeds**: Use `--seed` to iterate on promising results

8. **Combine references**: Use `--sref` + `--cref` together for consistent character and style

9. **Study the community**: Browse MidJourney's explore page to learn from effective prompts

10. **Iterate patiently**: Great results often take multiple attempts and refinements

---

### Prompt Templates

#### Photorealistic Portrait

```
[Ethnicity] [age] [gender] portrait, [expression], [clothing], shot on [camera] with [lens], [lighting type], [background], professional photography --ar 3:2 --v 7 --style raw
```

#### Fantasy Scene

```
[Character] in [location], [action], [art style], [lighting], [mood], highly detailed, epic composition --ar 16:9 --v 7 --s 500
```

#### Product Shot

```
[Product] on [surface], [background], studio lighting, commercial photography, minimalist, clean --ar 4:5 --v 7 --style raw
```

#### Concept Art Environment

```
[Location type], [time of day], [weather], concept art, matte painting style, cinematic, detailed --ar 21:9 --v 7 --s 400
```

#### Character Design

```
Character design sheet, [character description], multiple poses, [art style], white background, concept art --ar 3:2 --v 7
```

---

## Sources

- [Midjourney Parameter List](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List)
- [Midjourney Prompt Basics](https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics)
- [Style Reference Documentation](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference)
- [Character Reference Documentation](https://docs.midjourney.com/hc/en-us/articles/32162917505293-Character-Reference)
- [Personalization Documentation](https://docs.midjourney.com/hc/en-us/articles/32433330574221-Personalization)
- [Video Documentation](https://docs.midjourney.com/hc/en-us/articles/37460773864589-Video)
- [Version Documentation](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)
- [Multi-Prompts & Weights](https://docs.midjourney.com/hc/en-us/articles/32658968492557-Multi-Prompts-Weights)
- [Chaos/Variety Documentation](https://docs.midjourney.com/hc/en-us/articles/32099348346765-Chaos-Variety)
- [GPU Speed Modes](https://docs.midjourney.com/docs/fast-relax)
- [Printify Midjourney Guide](https://printify.com/blog/midjourney-prompts/)
- [AIarty Midjourney Cheat Sheet](https://www.aiarty.com/midjourney-prompts/midjourney-prompts-cheat-sheet.htm)
- [Tom's Guide - Midjourney V7](https://www.tomsguide.com/ai/midjourney-version-7)
- [Superside - Best Midjourney Prompts](https://www.superside.com/blog/midjourney-prompts)
- [AIarty - Photorealistic Prompts](https://www.aiarty.com/midjourney-prompts/midjourney-photorealistic-prompts.htm)
- [AIarty - Camera Prompts](https://www.aiarty.com/midjourney-prompts/midjourney-camera-prompts.htm)
- [Midlibrary - Styles & SREF Codes](https://midlibrary.io/)
- [Midlibrary - Cinematic Styles](https://midlibrary.io/tops/cinematic-styles-in-midjourney)
- [MLQ - Lighting Prompts](https://blog.mlq.ai/midjourney-lighting-prompts/)
- [Aituts - Camera & Lighting Prompts](https://aituts.com/midjourney-camera-prompts/)
- [Tokenized - 2000+ Styles Reference](https://tokenizedhq.com/midjourney-styles-reference/)
- [The AI Prompt Shop - Common Issues](https://theaipromptshop.com/blogs/midjourney/some-common-issues-to-avoid-when-creating-prompts-in-midjourney)
