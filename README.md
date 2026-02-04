# Flight Price Prediction

A machine learning-based web application that predicts flight prices based on various factors such as airline, source, destination, departure time, arrival time, and number of stops.

## Features

- **Flight Price Prediction**: Predict flight prices using a trained Random Forest model
- **Web Interface**: User-friendly Flask web application for easy interaction
- **PDF Report Generation**: Download prediction results as PDF reports
- **Comprehensive EDA**: Jupyter notebook with exploratory data analysis and visualizations
- **Model Training**: Includes data preprocessing and model training scripts

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/flight-price-prediction.git
   cd flight-price-prediction
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Ensure you have the following files in the project directory:
   - `model1.pkl` (trained model file)
   - `Data_Train.xlsx` (training dataset)
   - `Test_set.xlsx` (test dataset)

## Usage

1. Run the Flask application:
   ```bash
   python app.py
   ```

2. Open your web browser and navigate to `http://localhost:5000`

3. Fill in the flight details:
   - Departure Time
   - Arrival Time
   - Number of Stops
   - Airline
   - Source City
   - Destination City

4. Click "Predict" to get the estimated flight price

5. Optionally, download a PDF report of your prediction

## Dataset Description

The project uses flight booking data with the following features:

- **Airline**: The name of the airline (e.g., Jet Airways, IndiGo, Air India)
- **Date_of_Journey**: The date of the journey
- **Source**: Departure city
- **Destination**: Arrival city
- **Route**: Flight route (dropped during preprocessing)
- **Dep_Time**: Departure time
- **Arrival_Time**: Arrival time
- **Duration**: Total flight duration
- **Total_Stops**: Number of stops (0 for non-stop, 1 for 1 stop, etc.)
- **Additional_Info**: Additional flight information (dropped during preprocessing)
- **Price**: Flight price (target variable)

## Model Details

### Data Preprocessing
- Extracted day and month from Date_of_Journey
- Converted Dep_Time and Arrival_Time to hours and minutes
- Parsed Duration into hours and minutes
- Applied one-hot encoding to categorical variables (Airline, Source, Destination)
- Converted Total_Stops to numerical values

### Model Training
- **Algorithm**: Random Forest Regressor
- **Features Used**: 29 features including encoded categorical variables
- **Performance Metrics**:
  - R² Score: ~0.8 (approximate)
  - RMSE: ~2090 (approximate)

### Feature Importance
Top important features include:
- Airline_Jet Airways
- Total_Stops
- Duration_hours
- Source and Destination encodings

## Technologies Used

- **Python**: Core programming language
- **Flask**: Web framework for the application
- **Scikit-learn**: Machine learning library for model training
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib & Seaborn**: Data visualization
- **Jupyter Notebook**: Interactive development environment
- **xhtml2pdf**: PDF generation for reports

## Project Structure

```
flight-price-prediction/
│
├── app.py                      # Main Flask application
├── flight_price.ipynb          # Jupyter notebook with EDA and model training
├── model1.pkl                  # Trained Random Forest model
├── Data_Train.xlsx             # Training dataset
├── Test_set.xlsx               # Test dataset
├── requirements.txt            # Python dependencies
│
├── templates/
│   ├── home.html               # Main web interface
│   └── report.html             # PDF report template
│
├── static/                     # Static files (CSS, JS, images)
│
└── README.md                   # Project documentation
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Dataset source: Flight booking data
- Inspired by various machine learning projects on flight price prediction
