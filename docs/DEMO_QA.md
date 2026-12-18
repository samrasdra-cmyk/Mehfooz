Mehfooz - Muhammad Ihrar's Contribution

Project: Mehfooz - AI Glacial Flood Early-Warning System
Contributor: Muhammad Ihrar
Contribution areas: Sample Metrics Data, QA / Testing Notes, and Demo Video Walkthrough

Note: The Mehfooz project and demo video were developed by Samra Safdar. My contribution is documenting the sample metrics data, QA testing notes, and demo video walkthrough for the team.

1. Contribution Summary
I contributed to the Mehfooz project by preparing sample metrics documentation, documenting the quality-assurance test cases from the demo video review, adding team members names in the demo video, and sharing the project demo video with the team.

2. Sample Metrics Data
The following metrics are taken from the project demo video. These are sample/demo values shown in the application, not real satellite observations or validated flood predictions.

- Passu Glacial Lake: Area 6.78 km2, Outflow Channels None, Snowmelt Low, Expansion 1.00x, Risk Index 0.29, LOW RISK
- Shishper Glacial Lake: Area 8.74 km2, Outflow Channels None, Snowmelt Low, Expansion 1.00x, Risk Index 0.31, LOW RISK
- Surging Scenario (Test): Area 14.8 km2, New Channels Detected, Snowmelt High, Expansion 1.74x, HIGH RISK

Important: A lake-area increase by itself does not establish that a glacial flood is imminent. Real risk assessment requires suitable data, validated methods, and expert review.

3. QA / Testing Notes
Testing objective: To document checks for the main Mehfooz workflow, including lake selection, metrics display, risk classification, alert generation, and language support. The following cases were verified in the demo video.

- TC-01 Baseline Scenario: Expected LOW RISK alert. Result: Verified in demo - Risk Index 0.29, Safe Status alert generated
- TC-02 Surging Scenario: Expected emergency warning. Result: Verified in demo - Emergency GLOF warning generated
- TC-03 Multilingual Alert: Expected alert in English, Urdu, Sindhi, Pashto. Result: Verified in demo
- TC-04 Voice Alert: Expected audio alert. Result: Verified in demo - Audio played successfully
- TC-05 Lake Switching: Expected map and metrics update for Shishper / Passu. Result: Verified in demo
- TC-06 Map Views: Expected Satellite / Terrain view and zoom. Result: Verified in demo

Issues to watch for:
1. Missing or invalid sample data
2. Risk category not appearing
3. Alert generation failure
4. Incorrect or incomplete translated alert
5. Demo mode failing to load

4. Demo Video Walkthrough
Demo video: https://canva.link/rkam0hv9496asq9
Team members names added in video: Samra Safdar, Muhammad Ihrar, Hafiz Muhammad Salman & Zoha Kashif

5. Contributor Record
Name: Muhammad Ihrar
Role: Sample Metrics Data, QA / Testing Notes, and Demo Video Walkthrough
Project: Mehfooz - AI Glacial Flood Early-Warning System
