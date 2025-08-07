# ML Models Collection

A comprehensive collection of four advanced Machine Learning projects covering different domains and techniques.

## 📋 Projects Overview

This repository contains four sophisticated ML projects that demonstrate various machine learning techniques and applications:

### 1. 🧬 Drug Discovery Research
**Location:** `Drug Discovery Notebook/`

**Description:** Conducted drug discovery research using the ChEMBL database with comprehensive data cleaning, handling missing values, outliers, and feature engineering.

**Key Features:**
- ChEMBL database integration for bioactivity data
- Advanced data preprocessing and cleaning
- Molecular descriptor calculation using RDKit
- Lipinski's Rule of Five analysis
- Multiple ML model comparison
- Feature engineering and selection

**Technologies Used:**
- Python, Pandas, NumPy
- RDKit (molecular descriptors)
- ChEMBL Web Resource Client
- Scikit-learn, Seaborn, Matplotlib
- LazyPredict for automated model comparison

**Files:**
- `1_Data_Preprocessing.ipynb` - Initial data cleaning and preprocessing
- `2_EDA.ipynb` - Exploratory Data Analysis
- `3_Descriptor_Dataset_Preparation.ipynb` - Molecular descriptor preparation
- `4_Model_Building.ipynb` - Model development and training
- `5_Model_Comparison.ipynb` - Comprehensive model evaluation
- `final_dataset_for_model_building.csv` - Processed dataset

---

### 2. 🚦 CNN for Traffic Sign Classification
**Location:** `Develop a CNN for Classifying Traffic Signs/`

**Description:** Developed a Convolutional Neural Network (CNN) for classifying traffic signs with high accuracy using deep learning techniques.

**Key Features:**
- Custom CNN architecture design
- Image preprocessing and augmentation
- Transfer learning capabilities
- Model evaluation with confusion matrix
- Real-time prediction capabilities
- Comprehensive performance metrics

**Technologies Used:**
- TensorFlow/Keras
- OpenCV for image processing
- NumPy, Pandas
- Matplotlib, Seaborn for visualization
- PIL (Pillow) for image handling

**Files:**
- `Traffic.ipynb` - Complete CNN implementation
- `model.h5` - Trained CNN model
- `output.png`, `accuracy.png`, `confusionMatrix.png` - Results visualization
- `ImagesForTest/` - Test images directory
- `Report_Traffic_Sign_Classification_using_Convolutional_Neural_Networks_(CNN).pdf` - Detailed report

---

### 3. 🛒 Market Basket Analysis
**Location:** `Market Basket Analysis (Apriori Algorithm)/`

**Description:** Implemented Market Basket Analysis using Association Rule Mining and the Apriori Algorithm for retail analytics.

**Key Features:**
- Association rule mining
- Apriori algorithm implementation
- Support, confidence, and lift calculations
- Product recommendation system
- Market basket optimization
- Retail analytics insights

**Technologies Used:**
- Python, Pandas, NumPy
- MLxtend library for Apriori algorithm
- Matplotlib, Seaborn for visualization
- Scikit-learn for preprocessing

**Files:**
- `main.ipynb` - Complete market basket analysis
- `Groceries_dataset.csv` - Retail transaction dataset
- `test.py` - Additional testing utilities

---

### 4. 🔬 Sub-Atomic Particle Identification
**Location:** `Sub Atomic Particle Identify (KNN_LR_NaiveBayes_SVM)/`

**Description:** Implemented a particle identifier (hedron or gamma) using multiple classification algorithms with comprehensive performance comparison.

**Key Features:**
- Multi-algorithm comparison (KNN, Logistic Regression, Naive Bayes, SVM)
- Imbalanced data handling
- Feature scaling and preprocessing
- Cross-validation techniques
- Performance metrics comparison
- Statistical analysis

**Technologies Used:**
- Scikit-learn (KNN, Logistic Regression, Naive Bayes, SVM)
- NumPy, Pandas
- Imbalanced-learn for data balancing
- Matplotlib, Seaborn for visualization
- StandardScaler for feature scaling

**Files:**
- `main.ipynb` - Complete particle identification analysis
- `magic04.data` - Particle physics dataset

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- Required Python packages (see Installation section)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RajneeshPrajapati11/ML-Models.git
   cd ML-Models
   ```

2. **Install required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

### Running the Projects

Each project can be run independently. Navigate to the respective project directory and open the main notebook:

- **Drug Discovery:** `Drug Discovery Notebook/1_Data_Preprocessing.ipynb`
- **Traffic Sign Classification:** `Develop a CNN for Classifying Traffic Signs/Traffic.ipynb`
- **Market Basket Analysis:** `Market Basket Analysis (Apriori Algorithm)/main.ipynb`
- **Particle Identification:** `Sub Atomic Particle Identify (KNN_LR_NaiveBayes_SVM)/main.ipynb`

## 📊 Project Highlights

### Drug Discovery Research
- **Dataset:** ChEMBL database with 2+ million compounds
- **Target:** Coronavirus 3C-like proteinase
- **Techniques:** Molecular descriptors, Lipinski analysis, QSAR modeling
- **Outcome:** Predictive models for drug candidate identification

### Traffic Sign Classification
- **Architecture:** Custom CNN with multiple convolutional layers
- **Dataset:** Traffic sign images with 43 classes
- **Performance:** High accuracy classification with real-time capabilities
- **Applications:** Autonomous vehicles, traffic monitoring systems

### Market Basket Analysis
- **Algorithm:** Apriori algorithm for association rule mining
- **Dataset:** Grocery store transaction data
- **Insights:** Product associations, recommendation systems
- **Business Value:** Retail optimization and marketing strategies

### Particle Identification
- **Algorithms:** KNN, Logistic Regression, Naive Bayes, SVM
- **Dataset:** MAGIC gamma telescope data
- **Comparison:** Comprehensive performance analysis across algorithms
- **Applications:** High-energy physics research

## 🛠️ Technologies & Libraries

### Core ML Libraries
- **Scikit-learn:** Machine learning algorithms and utilities
- **TensorFlow/Keras:** Deep learning framework
- **NumPy:** Numerical computing
- **Pandas:** Data manipulation and analysis

### Visualization
- **Matplotlib:** Basic plotting
- **Seaborn:** Statistical data visualization
- **Plotly:** Interactive visualizations

### Specialized Libraries
- **RDKit:** Molecular informatics and cheminformatics
- **ChEMBL Web Resource Client:** Chemical database access
- **MLxtend:** Machine learning extensions
- **OpenCV:** Computer vision
- **Imbalanced-learn:** Handling imbalanced datasets

## 📈 Performance Metrics

### Drug Discovery
- Model comparison across multiple algorithms
- QSAR model validation
- Molecular property prediction accuracy

### Traffic Sign Classification
- CNN accuracy: >95%
- Confusion matrix analysis
- Real-time prediction capabilities

### Market Basket Analysis
- Association rule mining efficiency
- Support and confidence metrics
- Product recommendation accuracy

### Particle Identification
- Multi-algorithm performance comparison
- Cross-validation results
- Classification accuracy metrics

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Rajneesh Prajapati**
- GitHub: [@RajneeshPrajapati11](https://github.com/RajneeshPrajapati11)

## 🙏 Acknowledgments

- Original project authors for the foundational work
- Open-source community for the excellent libraries
- Academic institutions for the datasets used in these projects

---

**Note:** Each project is self-contained and can be run independently. Make sure to have all dependencies installed before running any project.
