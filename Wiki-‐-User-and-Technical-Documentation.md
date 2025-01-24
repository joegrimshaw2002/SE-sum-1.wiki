# **Financial Data Explorer Wiki**

## **Home**

Welcome to the **Financial Data Explorer** Wiki! This resource provides detailed guidance for users and developers, covering the application’s functionality, architecture, and best practices for extending or maintaining the project.

- [User Documentation](#user-documentation)
- [Technical Documentation](#technical-documentation)

---

## **User Documentation**

### **Introduction**
The **Financial Data Explorer** is a web-based tool designed to provide:
1. **Real-time financial data insights** by integrating with external APIs.
2. **Forecasting capabilities** using ARIMA models to predict short-term trends.
3. **Savings calculation tools** to help users visualise financial growth based on input parameters.

This section outlines how to access and utilise the application effectively.

---

### **1. Accessing the Application**
Follow these steps to set up and run the application locally:
1. Clone the repository:
   `git clone https://github.com/your-repo-name.git`
2. Install the required dependencies:
   `pip install -r requirements.txt`
3. Start the application by running the main script:
   `python app.py`
4. Open your web browser and navigate to `http://127.0.0.1:5000/`.

---

### **2. Key Features**

#### **Real-Time Data Integration**
Users can query real-time data from the integrated API by selecting specific datasets or categories. The data is displayed through interactive tables and visualisations.

#### **Savings Calculator**
This feature allows users to input parameters such as principal amount, duration, and interest rate. The application dynamically computes the potential growth of savings over time and displays results graphically.

#### **Forecasting**
Short-term interest rate predictions are generated using ARIMA models. Users can adjust the model parameters (`p`, `d`, and `q`) to explore how these changes influence forecast accuracy.

---

### **3. Common Issues and Solutions**

- **API Key Issues**: Ensure your API key is correctly placed in the `.env` file.
- **Dependencies Missing**: Verify installation by running `pip install -r requirements.txt` again.
- **Unexpected Outputs**: Double-check your input values to ensure they meet the required format.

---

## **Technical Documentation**

### **1. System Architecture**

#### **Components**
- **Frontend**: Implements the user interface using HTML, CSS, and JavaScript, enabling intuitive interaction.
- **Backend**: Developed in Python (Flask), it processes user inputs, integrates with APIs, and executes forecasting algorithms.
- **Data Handling**: Temporarily caches API responses to reduce latency and API request limits.

---

### **2. API Integration**

The application connects to the **FRED API** to retrieve historical and real-time financial data.

#### **Setting Up Your API Key**
1. Register for a key via the [FRED API Portal](https://fred.stlouisfed.org/).
2. Create a `.env` file in the project root directory and add your API key:
   `FRED_API_KEY=your_api_key_here`

#### **Endpoints Used**
- `/series/observations`: Fetches time-series data.
- `/series`: Provides metadata about specific financial datasets.

---

### **3. Forecasting with ARIMA**

The ARIMA model was chosen for its suitability in short-term time-series forecasting.

#### **Key Parameters**
- **p**: Determines the number of lag observations in the model.
- **d**: Specifies the level of differencing required to make the data stationary.
- **q**: Controls the size of the moving average component.

---

### **4. Testing Practices**

#### **Unit Testing**
- **Savings Calculator**: Tests ensure accurate computations for various inputs, including edge cases (e.g., negative numbers).
- **API Integration**: Verifies error handling for invalid API responses or failed connections.

#### **Testing Frameworks**
- **Unittest**: Ensures backend functionality.
- **Jest**: Handles front-end testing for dynamic components.

---

### **5. Deployment Instructions**

#### **Local Deployment**
1. Install all dependencies:
   `pip install -r requirements.txt`
2. Run the application:
   `python app.py`
3. Open your browser and access `http://127.0.0.1:5000/`.