# Rotated Character Bounding Boxes from Scratch
 
Oriented bounding box estimation for individual characters in grayscale images, implemented from scratch with NumPy. No OpenCV, scikit-image or other computer vision libraries are used for the core algorithm. They are used only to load images and to check results.
 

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
<<<<<<< HEAD
| <img src="docs/example_input.png" alt="Example input" width="200"> | <img src="docs/example_output.PNG" alt="Example output: rotated bounding boxes around each character" width="600"> |
=======
| <img src="docs/example_input.png" alt="Example input" width="200"> | <img src="docs/example_output.PNG" alt="Example output: rotated bounding boxes around each character" width="800"> |
>>>>>>> 4af321e69d7f0b1af1a6a6d0cb7dcb9e81b9c212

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
 
- Runtime: [TODO: e.g. ~X ms per image, Y s for the full set, on CPU model]
- Possible improvements: [TODO: e.g. vectorizing the labeling step, Numba]
 
## Results
 
[TODO: where the method works well and where it fails, ideally with one or two images each]


## Alternatives considered
 
The alternatives considered behind the method are documented in `METHOD.md`, which is not publicly available. Access can be granted on request.
 
## Data
 
The original dataset is not included completely in this repository but some examples are shown in `data/examples/` dir.
 
 
## Repository structure
 
```
.
├── data/              # synthetic sample images
├── src/               # TODO
├── main.py            # TODO
├── requirements.txt
└── README.md
```
 
## License
 

 
