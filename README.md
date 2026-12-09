# Rotated Character Bounding Boxes, From Scratch in NumPy
 
Oriented bounding box estimation for individual characters in grayscale images, implemented from scratch with NumPy. No OpenCV, scikit-image or other computer vision libraries are used for the core algorithm. They are used only to load images and to check results.
 
<!-- TODO: add a result image here, e.g. ![example](docs/example.png) -->

## Problem
 
Each input image contains a line of dark characters on a light background. For every character, the goal is to estimate the **minimum-area rotated rectangle** that encloses it, described by:
 
| Field      | Meaning                                       | Unit    |
|------------|-----------------------------------------------|---------|
| `center_x` | x coordinate of the rectangle center          | pixels  |
| `center_y` | y coordinate of the rectangle center          | pixels  |
| `angle`    | rotation of the rectangle                     | radians |
| `width`    | side length along the rotated x axis          | pixels  |
| `height`   | side length along the rotated y axis          | pixels  |
 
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
 
[TODO: describe your pipeline in 4–6 steps, for example:]
 
1. **Binarization**: [TODO: thresholding approach, e.g. global / Otsu implemented in NumPy]
2. **Character segmentation**: [TODO: e.g. connected-component labeling, handling of multi-part characters such as `i` or `j`]
3. **Box estimation**: [TODO: e.g. PCA orientation, convex hull + rotating calipers]
4. **Post-processing**: [TODO: e.g. filtering noise blobs, merging fragments]

## Assumptions
 
[TODO: list the assumptions that make the method work, for example:]
 
- Dark text on a light, mostly uniform background
- [TODO]
- [TODO]

## Performance
 
- Runtime: [TODO: e.g. ~X ms per image, Y s for the full set, on CPU model]
- Possible improvements: [TODO: e.g. vectorizing the labeling step, Numba]
 
## Results
 
[TODO: where the method works well and where it fails, ideally with one or two images each]


## Alternatives considered
 
[TODO: other approaches you evaluated and why you chose this one]
 
## Data
 
The original dataset is not included in this repository. The images in `data/` are synthetic: [TODO: describe how they were generated].
 
## Usage
 
```bash
pip install -r requirements.txt
python main.py --input data/ --output results.json   # TODO: adjust to your entry point
``` 
 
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
 
[TODO: e.g. MIT]
 
 
