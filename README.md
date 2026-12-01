# Deep Neural Network Image Classification

NumPy implementations of deep neural network building blocks and their application to cat versus non-cat image classification.

## Notebooks

- [`deep_neural_network.ipynb`](deep_neural_network.ipynb): parameter initialization, forward propagation, binary cross-entropy cost, backpropagation, and gradient descent updates for two-layer and L-layer networks.
- [`neural_network_image_classification.ipynb`](neural_network_image_classification.ipynb): image preprocessing, model training, evaluation, misclassified-image analysis, and prediction on a custom image.

These code-only notebooks preserve my work from Andrew Ng’s DeepLearning.AI Neural Networks and Deep Learning course. Course instructions, grading cells, comments, and saved outputs have been removed.

## Running the notebooks

Use Python 3 with Jupyter Notebook or JupyterLab:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

The original course support files and image dataset are required and are not included:

- `dnn_utils.py` for the network implementation notebook.
- `dnn_app_utils_v3.py` and its required dataset files for the image classification notebook.
- `images/my_image.jpg` for the optional custom-image prediction cell; replace this path with your own image as needed.

Keep the support files alongside the notebooks and preserve the dataset paths expected by the course loader. Run the cells in each notebook from top to bottom. The application notebook imports its helper functions from `dnn_app_utils_v3.py`.

## Validation

Both notebooks pass notebook schema and Python syntax validation. Full dataset training has not been rerun in this repository.
