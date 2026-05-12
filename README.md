# Chronic Kidney Disease Analysis with PySpark

## Project Overview

This project demonstrates a comprehensive analysis of Chronic Kidney Disease (CKD) data using Apache PySpark. It serves as a complete example of big data processing techniques, machine learning, and healthcare analytics, designed to showcase PySpark proficiency for data engineering interviews.

## Features Demonstrated

### PySpark Concepts
- **RDD Operations**: Low-level distributed data processing with map, filter, reduce operations
- **DataFrame API**: Structured data manipulation, cleaning, and preprocessing
- **Spark SQL**: Complex analytical queries with aggregations and window functions
- **MLlib**: Distributed machine learning pipelines for classification
- **Pandas/NumPy Integration**: Seamless interoperability with popular data science libraries

### Data Engineering Best Practices
- Modular code structure with comprehensive documentation
- Error handling and data validation
- Performance optimization techniques
- Production-ready logging and monitoring patterns

## Dataset

The dataset contains medical features for CKD analysis including:
- Demographic information (age, gender, BMI)
- Vital signs (blood pressure, heart rate)
- Laboratory results (creatinine, BUN, eGFR, hemoglobin, etc.)
- Risk factors (diabetes, hypertension, smoking, family history)

## Project Structure

```
├── Chronic_Kidney_Disease_Analysis.ipynb  # Main analysis notebook
├── Testing_CKD_dataset.csv               # Dataset
├── README.md                              # Project documentation
├── requirements.txt                       # Python dependencies
└── .gitignore                            # Git ignore file
```

## Installation and Setup

### Prerequisites
- Python 3.8+
- Apache Spark 3.0+
- Java 8+

### Environment Setup

1. **Create Virtual Environment**:
```bash
python -m venv spark-env
source spark-env/bin/activate  # On Windows: spark-env\Scripts\activate
```

2. **Install Dependencies**:
```bash
pip install -r requirements.txt
```

3. **Start PySpark Session**:
The notebook handles Spark session initialization automatically.

## Usage

1. **Open the Notebook**:
```bash
jupyter notebook Chronic_Kidney_Disease_Analysis.ipynb
```

2. **Run All Cells**: Execute cells sequentially to see the complete analysis pipeline.

3. **Key Sections**:
   - Data Loading and Setup
   - RDD Operations
   - Data Cleaning and Preprocessing
   - SQL Analytics
   - Pandas/NumPy Integration
   - Feature Engineering
   - Model Training and Evaluation
   - Visualization and Insights

## Analysis Pipeline

### 1. Data Exploration
- Basic statistics and data profiling
- Missing value analysis
- Outlier detection and removal

### 2. Feature Engineering
- BMI categorization
- Blood pressure classification
- Risk score calculations
- Anemia indicators
- Metabolic syndrome scoring

### 3. Machine Learning
- Logistic Regression and Random Forest models
- Model evaluation with multiple metrics
- Feature importance analysis
- Confusion matrix analysis

### 4. Visualization
- Distribution plots
- Correlation analysis
- Model performance charts
- Risk factor prevalence

## Key Findings

- CKD progression correlates strongly with age, diabetes, and hypertension
- eGFR and serum creatinine are primary indicators of kidney function
- Random Forest model achieves ~85% accuracy in CKD stage prediction
- Early detection features (albuminuria, electrolyte imbalances) are crucial

## Technical Highlights

### Performance Optimizations
- Adaptive query execution
- Partition coalescing
- Caching strategies for iterative operations

### Code Quality
- Comprehensive comments explaining each operation
- Modular function design
- Error handling and validation
- Production-ready patterns

### Scalability Features
- Distributed processing capabilities
- Memory-efficient operations
- Configurable resource allocation



## Future Enhancements

- **Model Deployment**: MLflow integration for model serving
- **Pipeline Orchestration**: Apache Airflow for automated ETL
- **Real-time Processing**: Structured Streaming for live data
- **Advanced ML**: Deep learning models with TensorFlow/Spark integration
- **Monitoring**: Model drift detection and performance tracking

## Contributing

This is an educational project. For improvements or questions:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request with detailed description

## License

This project is for educational purposes. Please ensure compliance with data usage policies and privacy regulations when working with medical data.

## Acknowledgments

- Dataset source: Medical research community
- PySpark documentation and community resources
- Healthcare domain knowledge from medical literature

---

**Note**: This project is designed to be interview-ready, demonstrating both technical skills and the ability to deliver production-quality data engineering solutions.