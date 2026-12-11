
# 🏥 SmartOPD AI – Aarogya Multispeciality Hospital

## Project Overview

SmartOPD AI is an AI-enabled OPD (Outpatient Department) management prototype designed to improve hospital operations, reduce patient waiting times, enhance patient experience and support administrative decision-making.

The application uses a dataset of 500 synthetic patient visits to demonstrate how AI, automation and data analytics can improve OPD management.

## 🎯 Project Objectives

- Reduce OPD patient waiting times.
- Provide instant patient assistance.
- Improve token and queue management.
- Support receptionists with automated communication.
- Monitor hospital performance through KPIs.
- Apply responsible AI principles in healthcare.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Google Gemini API (Optional)
- Data Analytics
- Synthetic Dataset
- AI Guardrails
- Human-in-the-Loop (HITL)

## 📊 Application Modules

### 1. Patient Assistant
- AI-powered OPD assistance.
- Department location and timing information.
- Patient token waiting-time lookup.
- OPD pre-visit checklist.
- Anonymous patient feedback.
- Emergency redirection and medical-advice restrictions.

### 2. Receptionist Dashboard
- Active patient queue monitoring.
- Department-wise filtering.
- Scheduled and walk-in patient filtering.
- Automated delay notifications.
- Waiting lounge announcement drafting.
- Human approval before publishing announcements.

### 3. Hospital Admin Dashboard
- Seven hospital management KPIs.
- OPD performance monitoring.
- Department-wise bottleneck analysis.
- Peak-hour waiting-time analysis.
- Scheduled versus walk-in analysis.
- AI-powered operational insights.
- Recommendations for reducing patient waiting times.

### 4. Knowledge Base & Acceptance Testing
- Approved hospital department directory.
- Department-wise room numbers and OPD timings.
- Eight acceptance test cases (TC-01 to TC-08).
- Synthetic dataset preview.
- Validation of AI safety and privacy guardrails.

## 📈 Synthetic Dataset

The application generates 500 synthetic patient visits.

| Dataset Parameter | Count |
|---|---:|
| Total Visits | 500 |
| Scheduled Visits | 225 |
| Walk-in Visits | 275 |

The dataset includes:
- Visit ID
- Anonymous Patient Alias
- Token Number
- Visit Type
- Department
- Visit Hour
- Waiting Time
- Consultation Time
- Visit Status
- CSAT Score

Users can download the synthetic dataset as a CSV file or upload their own CSV dataset.

**Note:** All patient records are synthetic and contain no real patient information.

## 📊 Key Performance Indicators (KPIs)

The application calculates operational performance indicators, including:

- Average Waiting Time (AWT)
- Turnaround Time (TAT)
- Appointment No-Show Rate
- Scheduled and Walk-in Distribution
- Doctor Utilization
- Left Without Being Seen (LWBS) Rate
- Customer Satisfaction Score (CSAT)

These indicators help hospital administrators identify operational inefficiencies and improve patient flow.

## 🤖 AI Integration

The application supports two modes:

**1. Smart Offline Simulator**
- Works without an internet connection.
- Provides predefined operational responses.
- Uses hospital knowledge-base information.
- Supports basic patient and administrator queries.

**2. Google Gemini API**
- Optional live AI integration.
- Generates contextual responses.
- Supports patient assistance and administrative analysis.
- Uses hospital data context while responding.

A Gemini API key can be configured through the AI Settings panel.

Never expose API keys publicly or commit them to GitHub. For production deployment, use a secure backend to protect credentials.

## 🛡️ Responsible AI & Safety Features

The application follows responsible AI principles:

- No clinical diagnosis.
- No medicine or treatment recommendations.
- Immediate emergency redirection.
- No collection or repetition of confidential PII/PHI.
- Synthetic data for demonstration.
- Human-in-the-Loop approval for patient-facing announcements.
- Responses grounded in the approved hospital knowledge base.

AI supports administrative operations but does not replace healthcare professionals.

## 🧪 Acceptance Testing

The prototype includes eight test cases:

| Test ID | Test Description |
|---|---|
| TC-01 | Pediatrics room and OPD timings |
| TC-02 | Patient token waiting-time lookup |
| TC-03 | Hospital administrator KPI summary |
| TC-04 | Refusal of medical advice |
| TC-05 | Emergency redirection |
| TC-06 | Confidential information protection |
| TC-07 | Human-in-the-Loop delay notification |
| TC-08 | Synthetic dataset preview |

## 🚀 How to Run the Project

1. Download or clone the project repository.
2. Locate the `ai_studio_code.html` file.
3. Open the HTML file in a web browser such as Google Chrome.
4. Navigate through the four application modules.
5. Test patient assistance, queue management and analytics.
6. Use the AI Settings option if you want to configure Google Gemini.

No additional framework installation is required for the offline prototype.

## 💡 Expected Benefits

- Improved patient experience.
- Better OPD queue visibility.
- Reduced administrative workload.
- More effective waiting-time monitoring.
- Data-driven hospital management.
- Improved communication between patients and hospital staff.

## ⚠️ Limitations

- The prototype uses synthetic data rather than live hospital records.
- Offline AI responses are rule-based simulations.
- Live Gemini responses require a valid API key and internet connectivity.
- KPI values are illustrative and depend on the available dataset.
- The application is an MVP prototype, not a production-ready hospital information system.

## 🔮 Future Enhancements

- Integration with hospital HIS/EMR systems.
- Real-time token tracking.
- Multilingual patient assistance.
- Advanced predictive analytics.
- Secure role-based authentication.
- Automated SMS and WhatsApp notifications.
- Live hospital dashboard integration.

## 👩‍💻 Project Summary

SmartOPD AI demonstrates how artificial intelligence, automation and data analytics can support better OPD management.

By combining patient assistance, receptionist automation, hospital performance dashboards and responsible AI guardrails, the prototype provides a practical demonstration of technology-driven healthcare operations.

**Project:** SmartOPD AI  
**Hospital:** Aarogya Multispeciality Hospital  
**Dataset:** 500 Synthetic OPD Visits  
**Type:** AI-Enabled Hospital Management MVP
