# Requirements

Dependencies used by the notebooks in `notebooks/`.

## Terminal script

Run from the repository root:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scikit-image opencv-python Pillow tensorflow imutils jupyter
```

## Packages

| Package | Used for |
| --- | --- |
| `numpy` | array/matrix operations |
| `pandas` | loading and shaping `train.csv` / `validation.csv` |
| `matplotlib` | plots and figures |
| `seaborn` | confusion-matrix heatmap |
| `scikit-learn` | random forest models, scaling, metrics, train/test split |
| `scikit-image` | HOG feature extraction |
| `opencv-python` | image loading, resizing, colour histograms, Hu moments |
| `Pillow` | image resolution/orientation inspection |
| `tensorflow` | Keras MLP models |
| `imutils` | path helper imported by the random forest notebook |
| `jupyter` | running the notebooks |

TensorFlow requires a supported Python version (3.9–3.12). The notebooks were written for Python 3.
