🔧 Architecture Overview:

Manual Trigger → Data Processing → Dual ML Analysis → Decision Logic → Alert Generation → Email Dispatch

🤖 Multi-Agent Structure:

Prediction Agent: Two parallel Hugging Face API calls for redundancy
Decision Agent: Three IF nodes checking confidence, condition severity, and urgency
Notification Agent: Dynamic email formatting and SendGrid integration

⚙️ Key Features Implemented:

Parallel ML model processing for higher accuracy
Conditional branching based on confidence levels (>80% for urgent alerts)
Dynamic email content generation using SET node
Healthcare-specific urgency classification
Professional alert formatting with timestamps

