# kasami-proyecto-showcase
# Kasami Driving Simulator

Driving simulator with a Firebase-based backend that records the telemetry of each driving session, so it can later be analyzed with machine learning to generate AI-powered feedback for drivers.

Status: In development, as a graduation project for the B.S. in Software Development Engineering at CETI Colomos (expected completion: June 2027).
-->The production source code is kept private. This repository is a project showcase.

Overview
Kasami is a driving simulator designed to capture how a person drives and turn that data into useful feedback. Each session generates telemetry that is stored in the cloud, creating a dataset that will be used to produce personalized reports.

Key Features
- Driving session simulation.
- Telemetry storage for every session in Cloud Firestore.
- User authentication with Firebase Authentication.
- Data model designed to support later analysis (machine learning).
- Planned: AI-generated feedback reports for each driver.

Architecture (high level)

Simulator  ->  Backend  ->  Firebase (Firestore + Authentication)  ->  ML analysis (planned)  ->  Feedback report

My Role
I am responsible for the **backend** and the **Firebase integration** of the project:

- Integrating Firebase into the backend.
- Storing and organizing session telemetry in Firestore.
- Managing users with Firebase Authentication.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend and cloud | Firebase, Cloud Firestore, Firebase Authentication |
| Version control | Git, GitHub |
| Planned | Machine learning for feedback generation |

## Roadmap

- [x] Telemetry storage in Firebase
- [ ] Analysis of stored sessions
- [ ] Machine learning model for driving feedback
- [ ] AI-generated feedback reports

## Author

**Samantha de Lila Preciado Martínez**
Software Development Engineering student, CETI Colomos
GitHub: [Samanthadlila](https://github.com/Samanthadlila) | samanthadlila@outlook.com
