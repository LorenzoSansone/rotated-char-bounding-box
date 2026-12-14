# Rotated Character Bounding Boxes from Scratch
 
Oriented bounding box estimation for individual characters in grayscale images, implemented from scratch with NumPy. No OpenCV, scikit-image or other computer vision libraries are used for the core algorithm. They are used only to load images and to check results.

![Input image (left) and the estimated rotated boxes (right)](docs/example_result.png)

*Left: input image. Right: one rotated box per character, all aligned with the text line. The red crosses are the box centers, and the dots of `j` and `i` are merged into their characters.*

> [!IMPORTANT]
> The method, its assumptions, the alternatives considered and the source code are confidential and are not included in this public repository.
> Access can be granted on request. To ask for it, contact me and briefly explain why you need it (for example, to evaluate this work as part of a job interview)

## Problem
 
Each input image contains a line of dark characters on a light background. For every character, the goal is to estimate the **minimum-area rotated rectangle** that encloses it, described by:
 
| Field      | Meaning                                       | Unit    |
|------------|-----------------------------------------------|---------|
| `center_x` | x coordinate of the rectangle center          | pixels  |
| `center_y` | y coordinate of the rectangle center          | pixels  |
| `angle`    | rotation of the rectangle                     | radians |
| `width`    | side length along the rotated x axis          | pixels  |
| `height`   | side length along the rotated y axis          | pixels  |

An example input/output data is described in the following table:
| Input | Output |
|-------|--------|
| <img src="docs/example_input.png" alt="Example input" width="200"> | <img src="docs/example_output.PNG" alt="Example output: rotated bounding boxes around each character" width="800"> |

Output is a JSON file mapping each image to its list of boxes:
 
```json
{
  "sample_001.png": [
    { "center_x": 41.2, "center_y": 88.5, "angle": -0.12, "width": 22.4, "height": 30.1 },
    { "center_x": 67.9, "center_y": 87.3, "angle": -0.12, "width": 18.7, "height": 29.6 }
  ]
}
```

## Method
 
The method behind the method is documented in `METHOD.md`, which is not publicly available. Access can be granted on request.

## Assumptions
 
The assumptions behind the method are documented in `METHOD.md`, which is not publicly available. Access can be granted on request.

## Performance

- Runtime: ~193 ms per image, 19.3 s for the full set of 100 images, on an Intel Core i7-8565U @ 1.80 GHz (laptop CPU, single process). The time covers the whole pipeline, from binarization to the boxes in image coordinates; image loading and JSON writing are excluded.

- Possible improvements:
  - **Connected-component labeling**: the custom two-pass algorithm visits every pixel in a Python loop and is the most likely bottleneck. It could be replaced by run-length labeling (union-find on horizontal runs of ink pixels, so that the loop runs over runs instead of pixels).
  - **Theil–Sen regression**: the slopes of all pairs of centroids are computed in a double Python loop. They can be computed in a single vectorized NumPy step, although the gain is small because an image has only a few components.
  - **Parallelism**: the images are independent, so the full set can be processed in parallel, one image per process (e.g. with `multiprocessing`). The i7-8565U has 4 cores.
  - **Output**: `save_records` reads and rewrites the whole JSON file for every image. Collecting all the records and writing the file once at the end avoids this repeated I/O.

## Results
The method works well on most images: the orientation of the text line is estimated once per image, so all the boxes share a consistent angle, and every character gets its own box when the characters are well separated and the binarization keeps their strokes intact.

### Where it works well

- **Dots of `i` and `j`**: they are detected as small components and merged into their character, so each `i` and `j` gets a single box.
- **Broken strokes**: fragments split from a character by the binarization are merged back when they lie within the character's extent along the text line.

![Correct boxes on a line with i and j](docs/results_good.png)
*Bold font with well-separated characters (`jvzwurbedti`). Left: estimated boxes. Middle: Otsu binarization (t = 133). Right: straightened text in the line frame, with the components colored and the fitted line (Theil–Sen angle 13.96°). The dots of `j` and `i` are merged into their characters, giving 11 boxes for 11 characters.*

### Where it struggles

- **Characters too close to each other**: with some fonts adjacent characters touch, so they form a single connected component and get a single box. The pipeline has no step that splits touching characters.
- **Thin strokes**: the binarization can break characters with very thin parts into several components. Only the fragments that lie within another component's extent along the line are merged; fragments side by side along the line stay separate, so some boxes cover only a piece of a character.
- **Binarization trade-off**: since the background is exactly 255, treating every pixel below 255 as foreground keeps the thin strokes intact, but it thickens all the characters until neighbouring ones merge. An erosion can thin them again, and a dilation can reconnect broken strokes. The threshold, the erosion/dilation sizes and the connected-component step have to be balanced together, and no single setting suits every font.
- **Noise**: small components that are not characters produce extra boxes. When they are many (more than about 29% of the components, the breakdown point of Theil–Sen), they can also bias the estimated angle. Filtering out the components below a minimum area before the line fit gives cleaner results.

![Failure cases: touching characters and broken strokes](docs/results_failures.png)
*Serif font with thin strokes (`jfgwmoswoovkckjludax`, 20 characters). The binarization breaks the thin serifs, giving 34 components. 11 small ones are merged back (the dots of the two `j` and fragments of broken strokes), but 23 boxes remain for 20 characters: some fragments lie outside the extent of their character along the line and keep a box of their own.*

## Alternatives considered
 
The alternatives considered behind the method are documented in `METHOD.md`, which is not publicly available. Access can be granted on request.
 
## Data
 
The original dataset is not included completely in this repository but some examples are shown in `data/examples/` dir.
 
 
## Repository structure
 
```
.
├── data/
│   └── examples/             # sample input images (000.png … 003.png)
├── docs/                     # figures used in this README
│   ├── example_input.png     # example input (Problem)
│   ├── example_output.PNG    # example output with the rotated boxes drawn (Problem)
│   ├── example_result.png    # input vs. estimated boxes (top of the page)
│   ├── results_good.png      # success case: boxes, binarization, line fit (Results)
│   ├── results_good_1.png    # additional success case
│   └── results_failures.png  # failure case: thin strokes and broken characters (Results)
├── output/
│   └── result.json           # boxes estimated for each image, in the format above
├── .gitignore                # excludes the private files listed below
├── requirements.txt          # Python dependencies
├── LICENSE                   # MIT License
└── README.md
```

Not included in this public repository (excluded by `.gitignore`, available on request):

| Path | Content |
|------|---------|
| `rotated_char_bbox.ipynb` | the notebook with the full solution |
| `METHOD.md` | method, assumptions and alternatives considered |
| `data/images/` | the full dataset (100 images) |

## Installation

These steps are for anyone who has been given the full notebook (`rotated_char_bbox.ipynb`). It was developed with Python 3.12.

1. Clone the repository and put the notebook in its root folder:

   ```bash
   git clone https://github.com/LorenzoSansone/rotated-char-bounding-box.git
   cd rotated-char-bounding-box
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. Install the requirements:

   ```bash
   pip install -r requirements.txt
   ```

4. Put the input images in `data/images/`. The notebook reads its images from there and writes the boxes to `output/result.json`. To try it on the sample images only, copy `data/examples/*.png` into `data/images/`.

5. Open the notebook in Jupyter or VS Code, select the `.venv` kernel and run all cells.

## License

Released under the [MIT License](LICENSE).
 

 
