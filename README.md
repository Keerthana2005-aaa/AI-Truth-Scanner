# AI-TruthScan – Detecting AI-Generated Interview Responses

AI-TruthScan is a web application designed to analyze spoken interview responses and assess whether they are likely to be human-created or AI-generated.

The application combines speech recognition, AI-based text analysis using Google Gemini, and gaze analysis to examine audio and video responses. It aims to assist recruiters and HR professionals in evaluating interview responses.

## Features

- **Audio and Video Upload:** Upload existing audio and video recordings for analysis.
- **Live Audio Recording:** Record audio through the application.
- **Live Video Recording:** Capture video using a webcam.
- **Speech-to-Text Conversion:** Convert spoken responses into text using Google Speech Recognition.
- **AI-Based Analysis:** Use Google Gemini 1.5 Pro to analyze transcriptions and classify responses.
- **Filler Word Analysis:** Identify filler words such as "um", "uh", and "you know".
- **Gaze Analysis:** Use MediaPipe Face Mesh and iris landmarks to estimate looking-away behaviour in video recordings.
- **Custom Analysis Settings:** Select speech context and adjust the AI-generated probability threshold.
- **Probability Scores:** Display separate human-created and AI-generated probability scores.
- **Analysis Justification:** Provide a brief explanation of the classification.
- **Result Storage:** Save and retrieve analysis results using SQLite.

## Technologies Used

| Component | Technologies |
|---|---|
| Frontend | Streamlit |
| Backend | Flask |
| AI Analysis | Google Gemini 1.5 Pro |
| Speech Recognition | SpeechRecognition, Google Speech Recognition |
| Audio Processing | SoundDevice, Wavio |
| Video Processing | OpenCV, FFmpeg |
| Gaze Analysis | MediaPipe Face Mesh |
| Data Processing | NumPy, Regular Expressions |
| Database | SQLite |

## Project Structure

```text
AI-Truth-Scanner/
│
├── Backend/
│   └── Backend.py
│
├── Frontend/
│   └── app.py
│
├── .gitignore
├── LICENSE
├── README.md
├── Demo video
└── Project documentation PDFs
```

## Installation

### Prerequisites

- Python 3.7 or higher
- pip
- Google Gemini API key
- Webcam and microphone (for recording features)
- FFmpeg

### 1. Clone the Repository

```bash
git clone https://github.com/Keerthana2005-aaa/AI-Truth-Scanner.git
cd AI-Truth-Scanner
```

### 2. Install Dependencies

Install the required Python packages:

```bash
pip install streamlit flask requests google-generativeai SpeechRecognition sounddevice wavio opencv-python numpy mediapipe ffmpeg-python
```

FFmpeg must also be installed separately and made available in the system PATH.

### 3. Configure the Google Gemini API Key

Configure your Google Gemini API key in the backend before running the application.

Keep API credentials private and do not commit them to the repository.

### 4. Configure the Backend URL

Set the Flask backend URL in the frontend's `API_URL` variable so that the Streamlit application can communicate with the backend.

## Usage

### 1. Start the Backend

Open a terminal in the project directory:

```bash
cd Backend
python Backend.py
```

The Flask backend runs on port `5000`.

### 2. Start the Frontend

Open another terminal:

```bash
cd Frontend
streamlit run app.py
```

### 3. Access the Application

Open your browser and visit:

```text
http://localhost:8501
```

### 4. Analyze an Interview Response

1. Upload an audio or video recording, or record directly using the microphone or webcam.
2. Select the context of the speech:
   - General
   - Casual Conversation
   - Formal Interview
3. Adjust the AI-generated probability threshold.
4. Click **Analyze**.
5. View the transcription, gaze analysis, classification, probability scores and justification.
6. Access previously saved results through the **View Saved Results** section.

## API Endpoints

### Analyze Interview Response

- **Endpoint:** `/analyze`
- **Method:** `POST`
- **Request Format:** JSON

**Parameters:**

| Parameter | Description |
|---|---|
| `audio_bytes` | Audio data encoded as a hexadecimal string. |
| `video_bytes` | Video data encoded as a hexadecimal string. |
| `context` | Speech context. Default: `General`. |
| `threshold` | AI-generated probability threshold. Default: `50`. |

The request accepts either audio or video data.

**Response includes:**
- Transcription
- Gaze percentage
- Classification
- Human probability
- AI probability
- Justification

### Retrieve Saved Results

- **Endpoint:** `/results`
- **Method:** `GET`
- **Description:** Retrieves previously stored analysis records from the SQLite database.

## Database

The application uses SQLite to store analysis results in an `analysis_results.db` database.

Stored information includes:

- Record ID
- Transcription
- Classification
- Human probability
- AI probability
- Justification
- Timestamp

## Contributors

- Anusha G E
- Keerthana H

## Future Improvements

- Improve the reliability of AI-generated response detection.
- Expand dataset coverage to include more variations in interview responses.
- Explore integration with HR software and recruitment workflows.

## Disclaimer

The analysis results are estimates based on linguistic and visual patterns. Gaze behaviour alone cannot establish whether a candidate is reading from a script or being dishonest. Results should be interpreted as supporting information rather than definitive proof.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
