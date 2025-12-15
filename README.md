# 🏠 HousePriceNB - Housing Price Classification using Naive Bayes

## 📋 Project Overview
HousePriceNB is a machine learning project that classifies housing prices into High and Low categories using the Naive Bayes algorithm. Built with scikit-learn and designed for simplicity, this project demonstrates binary classification on real estate data using Gaussian Naive Bayes. It includes data preprocessing, model training, evaluation metrics, and visualization capabilities to help understand price patterns based on house features.

## 🎯 Objectives
- Classify houses into high-price and low-price categories using machine learning
- Implement Gaussian Naive Bayes algorithm for binary classification
- Provide comprehensive evaluation metrics (accuracy, confusion matrix, classification report)
- Visualize data patterns and model predictions with matplotlib
- Enable price prediction for new houses based on area and bedrooms
- Offer easy-to-use interface for CSV data upload and processing

## 📊 Dataset Information
| Attribute | Details |
|-----------|---------|
| **Input Format** | CSV file with housing data |
| **Required Columns** | Area (square footage), Bedrooms (count), Price (currency) |
| **Classification** | Binary (High Price = 1, Low Price = 0) |
| **Threshold** | Mean price of dataset used as classification boundary |
| **Features** | Area and Bedrooms used as independent variables |

## 🔧 Technical Implementation

### 📌 Algorithm
- **Model**: Gaussian Naive Bayes (GaussianNB)
- **Classification Type**: Binary (High vs Low price)
- **Features**: Area (continuous), Bedrooms (discrete)
- **Target Variable**: Binary class based on price threshold
- **Probability Estimation**: Gaussian distribution assumption for continuous features

### 🧹 Data Preprocessing
**Preprocessing Pipeline:**
- CSV file upload and loading via pandas
- Column name standardization and cleaning
- Binary target creation using mean price threshold
- Feature selection (area, bedrooms)
- Train-test split (80/20 ratio)
- No scaling required (Naive Bayes handles raw features)

### ⚙️ Training Architecture
**Classification Process:**
1. **Data Preparation**:
   - Load housing dataset from CSV
   - Create binary classification column (high_price)
   - Split data into training (80%) and testing (20%) sets

2. **Model Training**:
   - Initialize Gaussian Naive Bayes classifier
   - Fit model on training data
   - Calculate class probabilities and feature distributions

3. **Prediction**:
   - Predict price categories for test set
   - Generate probability estimates for new houses
   - Output binary classification (0 or 1)

### 📈 Evaluation Metrics
**Model Performance Assessment:**
- **Accuracy Score**: Overall classification accuracy percentage
- **Confusion Matrix**: True/False Positives and Negatives visualization
- **Classification Report**: Precision, recall, F1-score for each class
- **Visual Analysis**: Scatter plot showing actual vs predicted classifications

## 📊 Visualizations
- **Scatter Plot**: Area vs Price with actual data points
- **Prediction Overlay**: Model predictions displayed with scaled values
- **Color Coding**: Blue for actual data, red for predicted classifications
- **Grid Layout**: Clear gridlines for easy data interpretation

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Google Colab (for file upload functionality) or local Jupyter environment
- Required libraries: pandas, numpy, matplotlib, scikit-learn

### Installation
1. Clone the repository:
```bash
git clone https://github.com/zain-cs/HousePriceNB.git
cd HousePriceNB
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib scikit-learn
```

### Dataset Setup
Prepare your CSV file with the following columns:
- **Area**: Square footage of the house (numeric)
- **Bedrooms**: Number of bedrooms (numeric)
- **Price**: House price in currency (numeric)

Example CSV format:
```csv
Area,Bedrooms,Price
1500,3,250000
2000,4,350000
1200,2,180000
```

### Running the Classification
Execute the Python script in Google Colab or Jupyter:
```python
python housing_classification.py
```

This will:
- Prompt for CSV file upload
- Load and preprocess the data
- Train the Naive Bayes classifier
- Display evaluation metrics
- Show visualization of results
- Predict class for a sample house

## 📈 Usage Examples

### Basic Classification
```python
# Upload CSV and run classification
uploaded = files.upload()
df = pd.read_csv('housing_data.csv')

# Train model
model = GaussianNB()
model.fit(X_train, y_train)
```

### Predict for New House
```python
# Predict price category for new house
new_house = np.array([[2500, 3]])  # 2500 sqft, 3 bedrooms
predicted_class = model.predict(new_house)
print(f"Predicted Class: {predicted_class[0]} (1=High, 0=Low)")
```

### Custom Threshold
```python
# Use custom price threshold instead of mean
threshold = 300000  # Custom threshold value
df['high_price'] = (df['price'] > threshold).astype(int)
```

### Get Prediction Probabilities
```python
# Get probability estimates for predictions
probabilities = model.predict_proba(X_test)
print(f"Probability of High Price: {probabilities[:, 1]}")
```

### Evaluate Model Performance
```python
# Display detailed metrics
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

## 📮 Future Enhancements
- Support for additional features (location, age, amenities)
- Multi-class classification (Low, Medium, High price categories)
- Comparison with other algorithms (Decision Trees, Random Forest, SVM)
- Cross-validation for robust performance evaluation
- Feature importance analysis and selection
- Interactive web dashboard using Streamlit or Flask
- Automated hyperparameter tuning
- ROC curve and AUC score visualization
- Integration with real estate APIs for live data

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

### Contribution Guidelines
- Follow PEP 8 style guidelines for Python code
- Add comments for complex logic
- Update README.md with new features
- Include test cases for new functionality

## 📚 References
- **Scikit-learn Documentation**: [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
- **Gaussian Naive Bayes**: Probabilistic classification based on Bayes' theorem
- **Machine Learning Theory**: Pattern Recognition and Machine Learning by Bishop

## 🙌 Acknowledgments
- **Scikit-learn** for the machine learning framework
- **Pandas** for data manipulation and analysis
- **Matplotlib** for data visualization
- **NumPy** for numerical computations
- Open source community for continuous support

## 📞 Contact
Zain - [GitHub Profile](https://github.com/zain-cs)

Project Link: [https://github.com/zain-cs/HousePriceNB](https://github.com/zain-cs/HousePriceNB)

⭐ Star this repository if you found it helpful!