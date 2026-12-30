# How `pdf_to_editable_pptx.py` works

The script takes a flat PDF or screenshot, where the whole page is just pixels, and rebuilds it as a PowerPoint made of native shapes and live text.

It never copies the page image into the slide. It works out what is on the page, writes that down as a plain description called the **scene**, and draws the scene again with PowerPoint objects.

```
PDF / image
   │  1  rasterise                 load_pages
   │  2  read the text             ocr_words, words_to_lines
   │  3  work out font and size    style_lines
   │  4  erase the text            erase_text
   │  5  find flat-colour shapes   find_shapes
   │  6  read missed text          analyse (passes 2 and 3)
   │  7  name each shape           classify, border_of, trace
   │  8  measure shadows           fit_shadows
   │  9  build paragraphs, scene   paragraphs, analyse
   ▼
scene.json  ◄── 10  review by a VLM or JSON file   ask_vlm, apply_review
   │  11  write PowerPoint         write_pptx
   │  12  render and compare       verify
   ▼
slide.pptx
```

## Running it

```bash
pip install opencv-python numpy scipy pillow pytesseract pypdfium2 python-pptx requests
```

You also need the Tesseract program. LibreOffice is needed only for `--verify`.

```bash
# basic
python pdf_to_editable_pptx.py slide.pdf -o slide.pptx

# with a VLM check and a visual comparison
python pdf_to_editable_pptx.py slide.pdf -o slide.pptx --vlm anthropic --verify

# with corrections from a file instead of a VLM
python pdf_to_editable_pptx.py slide.pdf -o slide.pptx --review slide.review.json
```

| Option | What it does |
|---|---|
| `-o` | Output file. Default: the input name with `.pptx` |
| `--vlm anthropic` / `--vlm openai` | Sends the page image and the detected objects to a vision model |
| `--model` | Model or deployment name. Required with `--vlm openai` |
| `--review` | JSON file of corrections. If given, the VLM is not called for the pages it covers |
| `--lang` | Tesseract language, for example `eng+spa` |
| `--verify` | Renders the result and saves a comparison picture |

API keys come from environment variables: `ANTHROPIC_API_KEY`, or `OPENAI_API_KEY` plus `OPENAI_BASE_URL` for Azure and other compatible endpoints.

## Step by step

The examples come from the IGNIS slide.

### Step 1: Turn the page into pixels
`load_pages`

- A PDF page is rendered at up to 600 dpi, with the longest side capped at 6000 px.
- A screenshot narrower than 3600 px is enlarged so that small text can be read.
- The script remembers the scale in pixels per point. Every later measurement is converted back to points with it, which is how objects end up in the right place.

*IGNIS: 6000 × 4500 px for a 720 × 540 pt page, or 8.33 px per point.*

### Step 2: Read the text
`ocr_words`, `words_to_lines`

- Tesseract returns each word with its position and a confidence score. Words below 30 are dropped.
- The script rebuilds the lines itself, because Tesseract can join text from two neighbouring columns. Words are joined only if they sit at the same height and the gap is smaller than about one letter height.

### Step 3: Work out font, size, weight and colour
`style_lines`, `fit_text`

OCR gives the words but not their formatting, so the script tests candidates:

1. It draws each line in Arial, Calibri, Times New Roman, Cambria and Georgia, in regular and bold.
2. It scales each version to the same width as the original text.
3. It measures how well the two overlap. The best overlap gives the font, weight and size.
4. All lines vote on the main font of the page, and that font gets a small advantage in close calls.
5. Each word is then checked for a different weight or colour, so one bold red phrase in a normal sentence is kept.
6. Nearly identical sizes are merged, and sizes very close to a half point are rounded to it.

Lines with a poor overlap and low confidence are discarded, because they are usually OCR "reading" part of a picture.

### Step 4: Erase the text
`erase_text`

Text pixels are painted over with the background colour around them. This leaves a clean page of shapes, so letters are not mistaken for objects.

### Step 5: Find the shapes
`find_shapes`, `is_sharp`

1. The most common colour is taken as the page background.
2. The script lists the other flat colours on the page.
3. For each colour, OpenCV finds the connected areas of that colour.
4. Each area must have a **sharp edge**. A real shape changes colour suddenly at its border; a shadow fades gradually. This test stops shadows from becoming objects.
5. If the source is blurry, the edge is placed halfway through the blur.

*IGNIS: 32 flat-colour areas before clean-up.*

### Step 6: Go back for missed text
second and third passes inside `analyse`

- **Second pass:** coloured boxes that seem to contain something but have no text yet are cropped, converted to black on white and read again.
- **Third pass:** letter-sized leftovers are read on their own. They are accepted only if the text, redrawn in a real font, matches the pixels.

If anything new is found, steps 4 and 5 run again.

*IGNIS: the page number "6" was found in the third pass.*

### Step 7: Decide what each shape is
`classify`, `border_of`, `trace`, `shapes_to_elements`

- **Standard shapes:** each area is compared with PowerPoint's rectangle, rounded rectangle, ellipse, triangle, diamond, arrow, pentagon and chevron. It needs about 96% overlap to match, or slightly less for very small shapes. Arrow proportions are measured too.
- **Lines:** long, very thin areas become real lines, including diagonal ones.
- **Borders:** the script looks outward from each side of a box for a thin band of constant colour. If at least three sides agree, it becomes the shape's outline.
- **Hollow shapes:** frames and rings become unfilled shapes with an outline.
- **Everything else**, such as clipart, is traced into smooth curves and becomes a freeform shape with editable points. Holes, like the centre of a gear, stay open.

*IGNIS: 5 boxes with white borders, 5 arrows, 5 bars and 9 lines.*

### Step 8: Measure the shadows
`fit_shadows`

- Each shadow is described by strength, distance, direction and blur.
- SciPy adjusts those values until a simulated shadow matches the pixels around the shape.
- This runs three times, because shadows of neighbouring shapes overlap.
- Similar shapes with similar results share one setting, so the slide stays consistent.
- Faint patches that a shadow already explains are removed.

### Step 9: Build paragraphs and the scene
`paragraphs`, end of `analyse`

- Lines with the same style, alignment and spacing are merged into one paragraph, so the text reflows when edited. A line drawn between them keeps them apart.
- Alignment is left, centre or right, depending on which edge lines up best.
- Text centred in a shape is placed **inside** that shape.
- The largest text near the top becomes the slide title.
- Touching or nested pieces of clipart are grouped.
- Anything still unexplained, such as a photo or gradient, is kept as a cropped picture and **listed in the console**.

The result is saved as `<output>.scene.json`. It is useful for checking what was detected.

*IGNIS: 40 objects, made of 24 shapes and lines plus 16 text boxes. Five more texts sit inside the boxes.*

### Step 10: Review
`ask_vlm`, `apply_review`, `apply_rules`

Some mistakes cannot be solved from pixels. In Arial, a capital "I" and a small "l" look the same, so OCR read "AI" as "Al".

With `--vlm`, the model receives the page image and the list of detected objects, and returns corrections as JSON. `--review` reads the same format from a file:

```json
{
  "text":   {"t4": ["Power is the bottleneck for AI, not chips"]},
  "names":  {"s4": "Arrow: Why Now?"},
  "drop":   ["s12"],
  "groups": {"Gear icon": ["s7", "s8"]}
}
```

The model can fix text, rename, remove and group objects. It cannot move or redraw them, so positions always come from the measurements. It can also report something as `missing`, which is printed but not added.

A few built-in rules then fix common mix-ups such as "Al" to "AI", so this works without a VLM too.

With `--vlm`, the answer is saved as `<output>.review.json`. You can edit it and reuse it with `--review`. IDs such as `s4` can change if the input or the detection code changes, so check them against the scene file first.

### Step 11: Write the PowerPoint
`write_pptx`, `freeform`

- The slide gets the same page size as the source.
- The main colours and font are written into the theme, and shapes refer to them. Changing the theme colours then recolours most of the slide.
- Each scene object becomes a native shape, line, text box or freeform, with its measured fill, border and shadow.
- Text boxes are sized so that lines break in the same places as in the original.
- Every object gets a readable name for the Selection Pane.

### Step 12: Check the result
`verify`, only with `--verify`

LibreOffice renders the new slide, and the script compares it with the source. It prints the difference and saves `<output>_compare_p1.png`, showing original, result and difference side by side.

*IGNIS: 0.76% of pixels differ noticeably, mostly at text edges.*

## Files it creates

| File | When | Purpose |
|---|---|---|
| `slide.pptx` | always | The editable slide |
| `slide.scene.json` | always | Everything detected, with positions in points |
| `slide.review.json` | with `--vlm` | The model's corrections, reusable with `--review` |
| `slide_compare_p1.png` | with `--verify` | Original, result and difference, one file per page |

## Known limits

- **Tables and charts** become separate shapes and text, not PowerPoint tables or charts.
- **Photos and gradients** stay as pictures.
- **Italics and underlines** are not detected as text formatting.
- **Fonts** outside the five tested are replaced by the closest of them.
- **Bullets** are not turned into PowerPoint bullet lists.
- **Multi-page PDFs** are processed page by page, but all slides use the size of the first page. Only single-page files have been tested.
- **The VLM calls** have been tested only against a mock server, not a live model.
- **Layout** has been checked in LibreOffice, not in PowerPoint, where text may sit slightly higher or lower.

## Settings to change first

| Setting | Where | Change it when |
|---|---|---|
| `COLOR_TOL` (8) | top of file | One shape splits into pieces: raise it. Two similar colours merge: lower it |
| `EDGE_STEP` (14) | top of file | Pale shapes are missed: lower it. Shadows become shapes: raise it |
| `MAX_PX` (6000) | top of file | The script is too slow or uses too much memory: lower it |
| `FONTS` | before `font_file` | Your slides use another font: add its name and font files |
| `OCR_RULES` | before `apply_rules` | The same OCR mistake keeps coming back |