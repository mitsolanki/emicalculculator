# EMI Calculator - Flask Web Application

A fully responsive EMI (Equated Monthly Installment) calculator built with Python Flask, HTML, CSS, and JavaScript.

## Features

- 🏦 Calculate EMI for any loan amount, interest rate, and tenure
- 📱 Fully responsive design (mobile, tablet, desktop)
- 🎨 Modern, clean UI with smooth animations
- ✅ Real-time input validation
- 📊 Detailed results with loan summary
- 🔄 Easy recalculation functionality
- 📋 Click-to-copy result values
- ⌨️ Keyboard shortcuts (Ctrl+Enter to calculate)

## Project Structure

```
emi-calculator/
├── app.py                 # Flask backend application
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html        # Main HTML template
├── static/
│   ├── style.css         # CSS styling
│   └── script.js         # JavaScript functionality
├── todo.md               # Development plan
└── README.md             # This file
```

## Installation & Setup

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the Flask application:**
   ```bash
   python app.py
   ```

3. **Open your browser and navigate to:**
   ```
   http://localhost:5000
   ```

## Usage

1. Enter the loan amount in rupees (₹)
2. Enter the annual interest rate (%)
3. Enter the loan tenure in years
4. Click "Calculate EMI" to get results
5. View detailed breakdown including:
   - Monthly EMI amount
   - Total amount payable
   - Total interest
   - Loan summary

## EMI Formula

The calculator uses the standard EMI formula:

```
EMI = [P × R × (1+R)^N] / [(1+R)^N – 1]
```

Where:
- P = Principal loan amount
- R = Monthly interest rate (annual rate / 12 / 100)
- N = Number of monthly installments

## Responsive Design

The application is fully responsive and works seamlessly on:
- 📱 Mobile devices (320px and up)
- 📱 Tablets (768px and up)
- 💻 Desktop computers (1024px and up)

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Development

Built with:
- **Backend:** Python Flask 2.3.3
- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Styling:** CSS Grid, Flexbox, CSS Variables
- **Icons:** Unicode Emojis
- **Fonts:** System fonts (Segoe UI, etc.)

## License

This project is open source and available under the MIT License.