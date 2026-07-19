# Horse or Human Classifier

A machine learning model to classify images as containing either a horse or a human.

## Project Structure

```
horse_or_human/
├── .gitignore
├── README.md
├── horse-or-human/          # Main dataset
│   ├── horses/              # Horse images
│   └── humans/              # Human images
├── test/                    # Test images
├── validation-horse-or-human/  # Validation dataset
│   ├── horses/              # Validation horse images
│   └── humans/              # Validation human images
└── *.ipynb                  # Jupyter notebooks
```

## Setup

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab
- TensorFlow / Keras (or your preferred ML framework)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd horse_or_human
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
```

3. Install dependencies:
```bash
pip install tensorflow keras jupyter numpy pandas matplotlib
```

## Usage

### Training the Model
Open and run the training notebook:
```bash
jupyter notebook horse-or-human/training.ipynb
```

### Testing the Model
```bash
jupyter notebook test-notebook.ipynb
```

## Dataset

The dataset contains images of horses and humans organized into:
- **Training set** (`horse-or-human/`)
- **Validation set** (`validation-horse-or-human/`)
- **Test set** (`test/`)

## Model Architecture

This project uses a Convolutional Neural Network (CNN) for binary classification:
- Input: Image
- Output: Horse (0) or Human (1)

## Results

Add your model performance metrics here:
- Accuracy: 
- Loss: 
- F1 Score: 

## Notes

- Large model weights should be added separately or via Git LFS

## License

[Add your license here]

## Author

[Add your information here]