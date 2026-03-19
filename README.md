# Guidewire-hackathon
📌 1. Overview

GigShield AI is an AI-powered parametric insurance platform designed for gig workers like Swiggy/Zomato delivery partners.

👉 It automatically detects external disruptions (rain, heat, pollution) and protects workers’ income by triggering instant payouts without manual claims.

📌 2. Problem Statement

Gig workers depend on daily earnings, but:

Heavy rain 🌧️ → fewer orders

Extreme heat 🔥 → unsafe working conditions

Pollution 🌫️ → health risks

Curfews 🚫 → no work

👉 These cause 20–30% income loss and
👉 Currently, no protection system exists

📌 Workers bear full loss themselves.

💡 3. Solution

GigShield AI provides:

✅ AI-based risk prediction
✅ Weekly affordable insurance
✅ Automatic disruption detection
✅ Zero-touch claims
✅ Instant payouts

👉 System detects problem → calculates loss → pays money automatically

⚙️ 4. Solution Details (Tech + Features)
🔹 Technologies Used

Frontend → React / Flutter

Backend → Node.js / Express

Database → MongoDB

AI/ML → Python (Scikit-learn)

APIs → Weather API, GPS, Mock platform API

Payments → Razorpay (Test Mode)

🔹 Core Features
✅ 1. Dynamic Weekly Pricing

AI calculates premium based on:

Location risk

Weather patterns

Earnings history

✅ 2. Parametric Triggers

System uses predefined rules:

Rainfall > 20mm

Temperature > 42°C

AQI > 300

Earnings drop > 40%

👉 Trigger hit → claim auto-generated

✅ 3. Zero-Touch Claims

No forms

No approvals

Fully automated

✅ 4. Fraud Detection

GPS spoof detection

Fake inactivity detection

Duplicate claim prevention

✅ 5. Instant Payout

👉 Formula:

Payout = Avg Daily Income × Loss %
🤖 5. Machine Learning Module
🔹 Modules Used
1. Risk Prediction Model

Predicts probability of disruption

Inputs:

Weather data

Location

Historical earnings

2. Dynamic Pricing Model

Calculates weekly premium

Example:

Low-risk area → ₹10

High-risk area → ₹30

3. Fraud Detection Model

Uses anomaly detection:

Unusual claims

Location mismatch

Fake activity

4. Prediction Alerts

Notifies worker:
👉 “Tomorrow high rain risk”

📖 6. Example Scenario (Very Important 🔥)

👉 Worker: Ramesh (Swiggy delivery boy)

Avg daily income = ₹800

Heavy rain occurs (Rainfall = 25mm)

Orders drop by 50%

👉 System detects:

Weather API → heavy rain

Earnings drop → confirmed

👉 Auto claim triggered

👉 Payout:

₹800 × 50% = ₹400

👉 ₹400 instantly credited 💰

👉 No manual action needed

🎯 7. Advantages

✅ Protects gig workers income
✅ Fully automated system
✅ Fast payouts (no delay)
✅ Affordable weekly plans
✅ AI-based smart pricing
✅ Fraud prevention system
✅ Scalable for entire India

👥 8. Target Users

Food delivery workers (Swiggy, Zomato)

Grocery delivery (Zepto, Blinkit)

E-commerce delivery (Amazon, Flipkart)

👉 Mainly:

Daily wage earners

Urban gig workers

🏁 9. Conclusion

GigShield AI acts as a financial safety net for gig workers by:

Using AI to predict risks

Automating insurance claims

Providing instant payouts
