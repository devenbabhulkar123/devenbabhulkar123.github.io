# AgriAI - AI-Powered Smart Irrigation Recommendation Engine

An easy-to-understand, dataset-driven AI software prototype built for college hackathons to demonstrate data-backed precision agriculture, water conservation, and smart crop management.

---

## 🌟 Key Problem Solved

Farmers traditionally irrigate crops using fixed calendar schedules or subjective experience rather than real-time agricultural and environmental parameters. This leads to:
- **Over-irrigation** (Nutrient leaching, root rot, electricity waste)
- **Under-irrigation** (Crop wilting, stunted growth, yield loss)
- **Groundwater depletion** and high operational pumping costs

**AgriAI** analyzes **20 explicit agricultural parameters** and delivers precise recommendations on:
1. Whether irrigation is required (`HIGH`, `MEDIUM`, or `LOW / NOT REQUIRED`)
2. Exactly how much water to apply in Liters (calibrated to field size in hectares)
3. The optimal time slot (e.g. 06:00 AM) to minimize thermal evaporation loss
4. How much water is saved compared to traditional fixed schedules

---

## 📊 Dataset Ingestion & Features

The project is built around `data/irrigation_dataset.csv` containing **10,000 agricultural field records** across **20 explicit columns**:

| Category | Dataset Columns Included |
| :--- | :--- |
| **Farm & Crop** | `Crop_Type`, `Crop_Growth_Stage`, `Season`, `Region`, `Field_Area_hectare` |
| **Environment** | `Temperature_C`, `Humidity`, `Rainfall_mm`, `Sunlight_Hours`, `Wind_Speed_kmh` |
| **Soil Conditions** | `Soil_Type`, `Soil_Moisture`, `Soil_pH`, `Organic_Carbon`, `Electrical_Conductivity` |
| **Irrigation History** | `Irrigation_Type`, `Water_Source`, `Mulching_Used`, `Previous_Irrigation_mm` |
| **Target Variable** | `Irrigation_Need` (`Low`, `Medium`, `High`) |

---

## 🚀 How to Run in VS Code

### Recommended Setup:
1. Open **VS Code**.
2. Open the project directory:
   `C:\Users\PARAS\.gemini\antigravity\scratch\AI-Smart-Irrigation\`
3. Install the **Live Server** extension in VS Code if not already installed.
4. Right-click `index.html` and select **"Open with Live Server"**.
5. The browser will open automatically at:
   `http://127.0.0.1:5500/index.html`

---

## 🔑 Demo Credentials

- **Username:** `admin`
- **Password:** `12345`

---

## ⏱️ 2-Minute Hackathon Demo Flow for Judges

1. **Step 1 — Login Screen (`index.html`)**:
   - Show judges the sleek glassmorphism login interface.
   - Click **"Access Dashboard"** using demo credentials `admin` / `12345`.

2. **Step 2 — Home Overview (`home.html`)**:
   - Highlight the **Problem vs Solution** comparison.
   - Point out the 5-Step System Architecture graphic:
     `Farm Data ➔ AI Analysis ➔ Recommendation ➔ Analytics ➔ Sustainable Farming`.

3. **Step 3 — Interactive Ingestion Engine (`demo.html`)**:
   - Show how inputs are organized into 4 logical dataset-aligned sections.
   - Adjust the **Soil Moisture** slider down to `15.0%` or up to `50.0%` to show live value badges.
   - Click **"Analyze My Farm"** to launch the multi-step AI progress modal animation.

4. **Step 4 — AI Decision Support Dashboard (`recommendation.html`)**:
   - Show the dynamic **Recommendation Banner** (`HIGH IRRIGATION REQUIRED` or `LOW IRRIGATION REQUIRED`).
   - Point out exact **Water Quantity in Liters**, **Best Time Slot**, **Water Savings (e.g. 30% saved)**, and transparent **"Why this recommendation?"** bullet points.

5. **Step 5 — Analytics Dashboard (`analytics.html`)**:
   - Showcase 4 interactive Chart.js visualizations (Water Consumption, Soil Moisture per Crop, Recommendation Breakdown, Farm Health).
   - Display the **Recent Prediction History** table updated live with your evaluation.

---

## 🛠️ Technology Stack

- **Frontend:** HTML5, Vanilla CSS3 (CSS Variables, Flexbox/Grid, Glassmorphism), Vanilla JavaScript (ES6 Modules)
- **Visuals & Charts:** Chart.js, Font Awesome 6, Google Fonts (Inter & Poppins)
- **Data Storage:** LocalStorage API (`loggedIn`, `farmInputs`, `recommendation`, `predictionHistory`)
- **Dataset:** 10,000-row agricultural dataset (`data/irrigation_dataset.csv`)

---

## 🔮 Future Roadmap (IoT & Real ML)

- **Capacitive IoT Sensors:** Direct telemetry integration with ESP32 / LoRaWAN soil moisture probes.
- **Live Weather API:** Automated OpenWeatherMap API precipitation forecasts.
- **Satellite Crop Stress:** Sentinel-2 satellite NDVI remote sensing integration.
- **Automated Solenoid Pumps:** Automatic relay actuation for precision drip systems.
- **WhatsApp / SMS Alerts:** Automated farmer notifications prior to scheduled irrigation cycles.
