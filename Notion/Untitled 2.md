1

2

3

4

5

6

7

8

9

10

11

12

13

14

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.1Vivi360 Architecture & TechnologyConfidentialConfidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportVivi360 SystemHigh LevelVivi360 Insight Engine• “Big Data” 70+ time series client observation data streams• Multi-level Predictive Power Machine Learning/Artificial Intelligence AlgorithmsViviCompanion Client App (IOS/Android)ViviCircle Supporter App (IOS/Android)Data:Vitals, BAC, Location, Sleep, Stress, Activity, Assessments, Engagement, Insights, Notifications, etcViviClinic Clinician App Access: https://app.viviclinic.comClinic Site(s)Google CloudData:• Court Admissible Breathalyzer Results• Stress Indicators• Geofence Violations• Relapse Pre-Cursor Detection• Behavior & Engagement Patterns• Vitals, Sleep, Stress, Activity• Notifications & Alerts • Reports• Insurance Re-imursement• etcData:Vitals, BAC, Location, Sleep, Stress, Activity, Assessments, Insights, Notifications, Messaging to Client, etcConfidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportVivi360 Architecture Tech StackHigh LevelDevicesContent-ButterCMSViviCompanionViviClinicViviCircleViviCompanionViviClinicViviCircleConfidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.4TechnologyFunction Technology UseWeb Browser Front End React Native, Java ViviClinicMobile apps React Native ViviCompanion/ViviCircleBackend Java Connect to Fitbit, Apple, Garmin, PolarStorage SQL Store external data for outcomes, closed loop system responseSecurity SSLIngest JSON Data flowFHIR GCP Healthcare API Storage of sensitive EHR. HIPAA CompliantScaleability Kubernetes Control resource management and scalability of appsAlgorithms Python ML/AI algorithms provides/controls the closed loop feedback system

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportVivi360 ArchitectureHigh Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.6SecurityTransactions from web browser using SSL connectionsGoogle FHIR HIPAA ISO/IEC 27001, 27017, and 27018 certifications and SOC 2Used to store patient and practitioner personal informationData flow/movement outside of FHIR is identified by a unique 28 digit alphanumeric identifierOtherBAA between customers and vendorsTerms and conditions and Privacy Policy agreement with patient, practitioners and supporters

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportData FlowHigh Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportServices (Micro)High Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportDatabases & StorageHigh Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportAuthenticationHigh Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.Continuous SupportScalabilityHigh Level Confidential

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.12Vendor/API’s/ToolsVendor Description Use/FunctionTryTerra API to connect IOT devices Connect to Fitbit, Apple, Garmin, PolarBACTrack API to connect breathalyzer Connect to BAC Mobile Pro for breathalyzer testSendGrid API to connect to email serviceSend verification and password reset to practitioners, patients, supportersTwilio API to SMS message serviceAWS API to Amazon facial recognitionFacial picture taken during BAC testButterCMS Web based CMS Manage content such as videos, articles, etcStrip API credit card service Web site and Mobile app shopping cart/purchase devices and subscriptionsIntelliJ IDE Development Tool - JetbrainsBE Java developmentXcode IDE Development Tool FE IOS developmentJupiter Python Code Development MI/AI algorithm development

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.13Google InstancesInstance Description UseDev Development Server Engineering to test code, proof of concept, etcStaging QA/Test Server Final test of features and functionsProduction Live Customer Server Live patients, practitioners, SupportersDevOps Dev Operations Monitor and enforce infrastructure compliance

Copyright © 2023 ViviHealth. All Rights Reserved. ViviHealth name and logo are trademarks of ViviHealth. Confidential & Proprietary.14Estimated Cost for Google – May 2024Production- Patients – 1100+- Practitioners – 307+