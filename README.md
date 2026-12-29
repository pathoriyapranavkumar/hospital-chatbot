# Hospital Query & Appointment Chatbot

A Python-based hospital assistant chatbot that helps users access hospital information and manage doctor appointments through a simple conversational interface.

## Features

- **Hospital Information:** Answers questions about departments, hospital timings, visiting hours and emergency services.
- **Doctor Availability:** Provides information about available doctors and consultation fees.
- **Appointment Booking:** Allows patients to book appointments through a conversational workflow.
- **Appointment Cancellation:** Allows patients to cancel existing bookings.
- **Intent Classification:** Uses Machine Learning to understand user queries.
- **Database Management:** Uses SQLite to manage doctors, appointment slots and bookings.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| LinearSVC | Intent classification |
| SQLite | Database management |

## Machine Learning Approach

The chatbot uses a TF-IDF vectorizer to convert text into numerical features and a Linear Support Vector Classifier (LinearSVC) to predict user intents.

Based on the predicted intent, the chatbot processes the request and provides an appropriate response.

## Project Structure

- `app.py` – Streamlit application
- `chatbot.py` – Main chatbot logic
- `database.py` – Database operations
- `dialogue_manager.py` – Conversation management
- `faq.py` – FAQ retrieval
- `slot_manager.py` – Appointment slot management
- `train_model.py` – Intent classification model training
- `setup_database.py` – Database initialization
- `data/` – Training data and FAQs
- `models/` – Trained ML model
- `tests/` – Testing scripts

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/pathoriyapranavkumar/hospital-chatbot.git
   cd hospital-chatbot
   ```

2. Create and activate a virtual environment.

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Initialize the database:

   ```bash
   python setup_database.py
   ```

5. Launch the application:

   ```bash
   streamlit run app.py
   ```

## Live Demo

[Try the Hospital Chatbot](https://hospital-chatbot-mini.streamlit.app/)

## Note

This is an academic project developed for learning and demonstration purposes. It uses fictional hospital and patient data and is not intended for real medical or hospital operations.

## Author

**Pranav Kumar**

- [GitHub](https://github.com/pathoriyapranavkumar)
- [LinkedIn](https://www.linkedin.com/in/pathoriyapranavkumar/)
