# Temperature Predictor

This project builds a **Temperature Predictor** using **Random Forest Regressor** trained on global weather data.  
It leverages weather, air quality, astronomical info (sunrise, sunset, moon phase), and geospatial features to predict real-time **temperature in Celsius**.

---

## Project Structure

- **`temperature_predictor.ipynb`** → Jupyter Notebook with the entire workflow: loading dataset, preprocessing, feature engineering, model training, evaluation, and visualization.  
- **`GlobalWeatherRepository.csv`** → Dataset containing ~89,000 entries of weather observations across the globe.

---

## Dataset

- **Entries**: ~89,248  
- **Columns**: 41  

### Features
- **Location data**: `country`, `latitude`, `longitude`, `timezone`
- **Weather data**: `temperature_celsius`, `humidity`, `wind_mph`, `precip_mm`, `uv_index`
- **Air quality**: `PM2.5`, `PM10`, `Ozone`, `CO`, `NO2`, `SO2`
- **Astronomical data**: `sunrise`, `sunset`, `moonrise`, `moonset`, `moon_phase`, `moon_illumination`
- **Derived features**: `day_duration`, `night_duration`

### Target variable
- `temperature_celsius`

---

## Workflow

1. **Data Loading**  
   Load `GlobalWeatherRepository.csv` into a Pandas DataFrame.

2. **Exploration & Cleaning**  
   - Check schema and null values.  
   - Drop irrelevant fields (country, names, timezone, duplicate temperature units).  

3. **Feature Engineering**  
   - Convert `sunrise`, `sunset`, `moonrise`, `moonset` into numerical `day_duration` and `night_duration`.  
   - Encode categorical columns (`condition_text`, `wind_direction`, `moon_phase`).  
   - Standardize numerical features.

4. **Modeling**  
   - Train a **RandomForestRegressor**.  
   - Perform train/test split.  
   - Evaluate using **R² score** and **Mean Squared Error (MSE)**.

5. **Visualization**  
   - Correlation heatmaps  
   - Feature importance plots  
   - Actual vs predicted temperature graphs  
