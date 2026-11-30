# Data Sonification: Image to Ambient Music
 
Turn any image into a calm, ambient piece of music, using nothing but the pixel values of the picture.
 
The project is a single Jupyter notebook that reads an image, converts it to a matrix of brightness values, and maps that matrix to notes. This technique is called **sonification**: representing data (here, an image) as sound. It lets you "hear" the structure of an image, such as its bright and dark regions, edges, and gradients.
 
A sample image (`lenna.png`) is included, so you can run the project right away.
 
## How it works
 
The image is treated as a table of numbers and "read" from left to right like a piece of sheet music:
 
| Image property | Musical meaning |
|---|---|
| x-axis (left → right) | time |
| y-axis (top → bottom) | pitch (top = high, bottom = low) |
| pixel brightness | loudness (dark pixels stay silent) |
 
Processing steps:
 
1. The image is converted to grayscale and resized to a small matrix (15 rows × N columns). Each cell holds the average brightness of one image region.
2. The contrast is stretched, so low-contrast or dark images still produce sound.
3. For every column (time step), the 3 brightest cells are turned into notes.
4. Notes are taken from a **major pentatonic scale**, so the result always sounds harmonious.
5. Notes are long and overlap each other, which gives the track its ambient feel.
6. The result is saved as a WAV file and played directly in the notebook.
The code works with any image: photos, paintings, screenshots, or generated graphics.
 
## Requirements
 
- **Python** 3.9 or newer
- **Visual Studio Code** with these extensions:
  - [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
  - [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)
- **Python libraries:**
  - `numpy`
  - `pillow`
  - `ipykernel` (lets VS Code run notebooks)
- Speakers or headphones
## Installation
 
### 1. Get the project
 
```bash
git clone https://github.com/zmod123456/data_sonification.git
cd data_sonification
```
 
Alternatively, download the repository as a ZIP file from GitHub and unpack it.
 
### 2. Create a virtual environment (recommended)
 
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate
 
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```
 
### 3. Install the libraries
 
```bash
pip install numpy pillow ipykernel
```
 
### 4. Open the project in VS Code
 
```bash
code .
```
 
Then open the file `data_sonification.ipynb`.
 
### 5. Select the kernel
 
In the top-right corner of the notebook click **Select Kernel** → **Python Environments** and choose the `.venv` environment created in step 2. It must be the same environment in which you installed the libraries.
 
## Usage
 
1. Run the first cell (`%pip install ...`) if you have not installed the libraries yet. You can skip it otherwise.
2. Run the second cell. It loads the code (it prints nothing and that is fine).
3. The third cell uses the included sample image:
```python
path = make_music("lenna.png", duration=30)
Audio(path)
```
 
   Run the cell.
4. After a few seconds an audio player appears below the cell. Press play.
5. The track is also saved as `output.wav` in the project folder.
 
To use your own image, copy it into the project folder and change the file name in the third cell, e.g. `make_music("my_image.jpg", duration=30)`.
 
Cells are run with the ▶ button next to each cell or with `Shift + Enter`.
 
## Configuration
 
Function parameters:
 
| Parameter | Default | Description |
|---|---|---|
| `image_path` | – | path to the input image |
| `duration` | `30` | length of the track in seconds |
| `step` | `0.4` | length of one time step in seconds (larger = slower tempo) |
| `out` | `"output.wav"` | name of the output file |
 
Constants at the top of the code cell:
 
| Constant | Default | Description |
|---|---|---|
| `SCALE` | `[0, 2, 4, 7, 9]` | scale as semitone offsets (major pentatonic) |
| `ROOT` | `48` | lowest note as a MIDI number (48 = C3) |
| `ROWS` | `15` | number of pitches (3 octaves × 5 notes) |
 
Try a minor pentatonic scale for a more melancholic mood:
 
```python
SCALE = [0, 3, 5, 7, 10]
```
 
## Troubleshooting
 
**`ModuleNotFoundError: No module named 'numpy'` (or `PIL`)**
The notebook is running in a different Python environment than the one where you installed the libraries. Select the correct kernel (installation step 5), or run `%pip install numpy pillow` in a notebook cell and restart the kernel.
 
**`FileNotFoundError` when loading the image**
The path is wrong. Use a path relative to the notebook folder (e.g. `"lenna.png"`) or an absolute path. Make sure the image is in the same folder as the notebook.
 
**No sound, or the file is broken (`RuntimeWarning` and `nan` values)**
The image is so dark that no pixel exceeds the brightness threshold (`0.3`), so the track is empty. Use a brighter image or lower the threshold in the code (`if column[r] < 0.3`).
 
**The audio player does not appear**
Make sure the third cell finished running and that its last line is `Audio(path)`. You can also open `output.wav` in any audio player.
 
## Project structure
 
```
data_sonification/
├── data_sonification.ipynb   # main notebook (run this)
├── lenna.png                 # sample image
├── README.md
└── output.wav                # generated after the first run
```

 
