# EMI Calculator - MVP Implementation Plan

## Files to Create:
1. **app.py** - Flask backend with EMI calculation logic and routes
2. **index.html** - Main HTML structure with responsive design
3. **style.css** - CSS styling with mobile-first responsive design
4. **script.js** - JavaScript for form handling and API calls
5. **requirements.txt** - Python dependencies

## Features:
- Input fields: Loan Amount, Interest Rate, Loan Tenure
- Calculate EMI button
- Display results: Monthly EMI, Total Amount, Total Interest
- Fully responsive design (mobile, tablet, desktop)
- Form validation
- Clean, modern UI

## Technical Stack:
- Backend: Python Flask
- Frontend: HTML5, CSS3, JavaScript
- Responsive: CSS Grid/Flexbox, Media queries
- API: RESTful endpoint for EMI calculation

## EMI Formula:
EMI = [P × R × (1+R)^N] / [(1+R)^N – 1]
Where:
- P = Principal loan amount
- R = Monthly interest rate (annual rate / 12 / 100)
- N = Number of monthly installments