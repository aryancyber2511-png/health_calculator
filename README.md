# BMI Health Tracker

A modern and responsive BMI Health Tracker web application that helps users calculate their Body Mass Index (BMI), receive a personalized health score, track progress over time, and generate downloadable health reports.

## Features

### BMI Calculation
- Calculates BMI using height and weight inputs.
- Categorizes users as:
  - Underweight
  - Normal Weight
  - Overweight
  - Obese

### Health Score System
Generates a health score out of 100 based on:
- BMI range
- Daily water intake
- Daily exercise duration

### Personalized Recommendations
Provides health suggestions based on:
- BMI category
- Hydration habits
- Physical activity levels

### BMI Visualization
- Interactive BMI gauge
- Visual indicator showing BMI position within standard ranges

### Health Score Breakdown
Displays:
- BMI contribution
- Water intake contribution
- Exercise contribution

### Progress Tracking
- Stores recent entries using Local Storage
- Displays up to 5 previous records
- Shows BMI trend using Chart.js

### PDF Report Export
Generate a downloadable PDF report containing:
- BMI results
- Health score
- Score breakdown
- Timestamp

### User Experience
- Fully responsive design
- Dark and light mode support
- Smooth animations and transitions
- Modern dashboard interface

## Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Chart.js
- jsPDF
- Local Storage API

## Project Structure

```
BMI-Health-Tracker/
│
├── index.html
└── README.md
```

## How It Works

1. Enter personal details:
   - Name (optional)
   - Age
   - Gender
   - Height
   - Weight
   - Daily water intake
   - Daily exercise duration

2. Click **Calculate My Health Score**.

3. The application will:
   - Calculate BMI
   - Determine BMI category
   - Compute a health score
   - Display recommendations
   - Save results to history

4. Export results as a PDF report if needed.

## BMI Formula

BMI is calculated using:

BMI = Weight (kg) / Height² (m²)

Example:

- Weight: 70 kg
- Height: 1.70 m

BMI = 70 / (1.70 × 1.70) = 24.2

## Health Score Calculation

| Component | Maximum Points |
|------------|---------------|
| BMI Range | 40 |
| Water Intake | 30 |
| Exercise | 30 |
| Total | 100 |

## Local Storage

The application stores:
- BMI history
- Health scores
- User entries

Data is stored locally in the browser and is not sent to any server.

## Installation

### Option 1: Run Locally

1. Clone the repository:

```bash
git clone https://github.com/your-username/bmi-health-tracker.git
```

2. Navigate to the project folder:

```bash
cd bmi-health-tracker
```

3. Open `index.html` in any modern web browser.

### Option 2: Deploy

Deploy easily using:
- GitHub Pages
- Netlify
- Vercel

No backend setup is required.

## Future Improvements

- User authentication
- Cloud-based data storage
- Weekly and monthly analytics
- Calorie tracking
- Nutrition recommendations
- Goal setting system
- Mobile application version

## Disclaimer

This application is intended for educational and informational purposes only. It does not provide medical advice, diagnosis, or treatment. Users should consult qualified healthcare professionals for medical guidance.

## License

This project is open-source and available under the MIT License.
