# Virtual Simulator for Counter-Hijacking and Sky Marshalling Operations

## PRJ_208 — Virtual Aviation Security Training Simulator

A browser-based training simulator designed to provide a virtual environment for practicing situational awareness, decision-making, reporting and crew coordination in simulated aviation security scenarios.

The system presents simulated cabin scenarios, evaluates trainee decisions, records performance and provides rule-based adaptive training recommendations.

---

## Project Overview

The Virtual Simulator for Counter-Hijacking and Sky Marshalling Operations is an educational simulation system designed to help trainees practice decision-making in simulated aviation security situations.

The simulator provides an interactive cabin interface in which trainees respond to scenario-based situations. The backend evaluates the selected decision, records the performance data and provides feedback. The performance dashboard presents training history, accuracy, scores, response times and topic-wise analysis.

The system also uses a rule-based adaptive mechanism to recommend scenarios and difficulty levels based on recorded performance.

**This project is an academic prototype and is not intended for real-world aviation security operations.**

---

## Objectives

- Develop an interactive virtual aircraft cabin training environment.
- Simulate decision-making situations through scenario-based exercises.
- Evaluate trainee responses.
- Record scores, decisions and response times.
- Provide performance feedback.
- Analyze trainee performance across different topics.
- Recommend training scenarios and difficulty levels using rule-based logic.
- Provide a dashboard for reviewing training progress.

---

## Features

### Virtual Aircraft Simulator
- Interactive passenger cabin interface.
- Simulated passenger positions.
- Scenario-based training.
- Decision options for trainees.
- Session timer.

### Decision Evaluation
- Evaluates trainee decisions against predefined scenario rules.
- Provides correctness feedback.
- Records score and response time.
- Displays training tips.

### Adaptive Training
- Analyzes saved training results.
- Identifies topics requiring additional practice.
- Recommends scenario difficulty.
- Selects recommended scenarios based on training history.

### Performance Dashboard
- Total training attempts.
- Unique trainee count.
- Correct decisions.
- Average score.
- Average response time.
- Decision accuracy.
- Recent session scores.
- Topic-wise performance analysis.
- Strengths and areas for improvement.
- Personalized training advice.

### Data Persistence
- Stores scenario training records using SQLite.
- Retrieves training history for dashboard analysis.
- Supports performance-based recommendations.

---

## System Architecture

The system consists of three primary components:

1. **Frontend:** HTML, CSS and JavaScript-based simulator and dashboard.
2. **Backend:** Python Flask REST API responsible for scenario evaluation, analytics and adaptive recommendations.
3. **Database:** SQLite database used to store training records.

### Architecture Flow

Trainee  
↓  
Web-Based Simulator  
↓  
Flask Backend API  
↓  
Decision Evaluation & Rule-Based Adaptive Engine  
↓  
SQLite Database  
↓  
Performance Analytics  
↓  
Web-Based Dashboard

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the web interface |
| CSS3 | Styling and responsive interface |
| JavaScript | Frontend interaction and API communication |
| Python | Backend development |
| Flask | API and server framework |
| SQLite | Data persistence |
| GitHub Pages | Frontend hosting |
| Render | Backend hosting |

---

## Project Structure

```text
sky-marshal-simulator/
│
├── backend/
│   ├── ai_engine.py
│   ├── app.py
│   ├── database.py
│   └── scenarios.py
│
├── data/
│   └── scenarios.json
│
├── frontend/
│   ├── dashboard.html
│   ├── index.html
│   ├── simulator.html
│   └── style.css
│
└── README.md
```

---

## Deployment

### Frontend

The frontend is hosted using GitHub Pages.

Repository:  
https://github.com/morox456/Simulator-system-for-counter-Hijack-and-sky-Marshalling-operations

Simulator:  
https://morox456.github.io/Simulator-system-for-counter-Hijack-and-sky-Marshalling-operations/frontend/simulator.html

Dashboard:  
https://morox456.github.io/Simulator-system-for-counter-Hijack-and-sky-Marshalling-operations/frontend/dashboard.html

### Backend

The backend is hosted on Render.

Backend URL:  
https://sky-marshal-backend.onrender.com

Status endpoint:  
https://sky-marshal-backend.onrender.com/api/status

The frontend communicates with the backend through HTTP API requests.

---

## How the System Works

1. The trainee accesses the simulator through a web browser.
2. A training scenario is displayed.
3. The trainee selects a decision.
4. The frontend sends the decision to the backend.
5. The backend evaluates the response using predefined scenario logic.
6. The system calculates performance information and feedback.
7. The training result is saved in the database.
8. The dashboard retrieves and displays performance analytics.
9. The adaptive engine analyzes saved training records and recommends scenarios and difficulty levels.

---

## Adaptive Training Mechanism

The adaptive engine uses rule-based logic to analyze recorded training performance.

The system considers training history, topic accuracy and scenario usage to recommend further practice.

The recommendation mechanism is intended to:

- Identify topics requiring improvement.
- Recommend appropriate training difficulty.
- Select scenarios based on performance.
- Encourage balanced topic coverage.

**The adaptive mechanism in this prototype is rule-based and does not use a trained machine-learning model.**

---

## API Overview

The Flask backend provides endpoints for simulator operations, training evaluation and analytics.

The backend includes functionality associated with:

- Backend status.
- Scenario evaluation.
- Training results.
- Performance analysis.
- Difficulty recommendations.
- Adaptive scenario recommendations.

The API is hosted on Render and is accessed by the frontend using HTTP requests.

---

## Testing

The prototype was tested for its major functional components, including:

- Backend connectivity.
- Simulator loading.
- Timer functionality.
- Decision interaction.
- Decision evaluation.
- Feedback generation.
- Score recording.
- Response-time recording.
- Training record persistence.
- Dashboard data retrieval.
- Topic-wise performance analysis.
- Adaptive scenario recommendation.
- Difficulty recommendation.

---

## Limitations

- The simulator uses predefined training scenarios.
- Evaluation is based on predefined rules.
- The adaptive system is rule-based rather than machine-learning-based.
- The simulation does not replicate real aircraft environments.
- The system is intended for academic demonstration and training research.
- It is not an operational aviation-security system.

---

## Future Scope

- Integration of more diverse training scenarios.
- Advanced AI-based scenario generation.
- Machine-learning-based performance prediction.
- More advanced adaptive training algorithms.
- Immersive VR and XR cabin simulations.
- Real-time multi-user training.
- Advanced trainee analytics.
- Improved scenario customization.
- Integration with structured training evaluation frameworks.

---

## Project Information

**Project ID:** PRJ_208

**Project Title:** Virtual Simulator for Counter-Hijacking and Sky Marshalling Operations

**Institution:** Presidency University, Bengaluru

---

## Disclaimer

This project is developed for academic, educational and simulation purposes only. The scenarios, decisions and feedback provided by the system are fictional training content and should not be interpreted as real-world aviation security procedures or operational guidance.
