# Earthquake Data Explorer

A Python web application that collects, stores and visualises earthquake data from the USGS API. Users can explore earthquake activity, manage records and ask an AI assistant questions about the dataset.

## Features

- **User accounts:** Register and log in securely.
- **Earthquake data:** Fetch real-world earthquake records from the USGS API.
- **Data exploration:** Search, sort and filter earthquake records.
- **Dashboard:** Interactive charts and statistics showing earthquake activity.
- **Record management:** Add, edit and delete database records.
- **AI assistant:** Ask questions about the earthquake dataset using Groq.
- **Automated testing:** Tests for authentication, database operations and AI functionality.

## Technologies Used

| Area | Technology |
|---|---|
| Programming language | Python |
| Data processing | pandas |
| API requests | requests |
| Web application | Streamlit |
| Database | SQLite |
| AI integration | Groq API |
| Automated testing | pytest |

## Getting Started

### Requirements

- Python 3.13 or later
- Git

### Installation

Clone the repository and enter the project folder:

```bash
git clone https://github.com/M01085580/CST1510_CW2.git
cd CST1510_CW2
```

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Fetch the earthquake data and load it into the database:

```bash
python fetch_data.py
python load_data.py
```

Start the application:

```bash
streamlit run main.py
```

## AI Configuration

The AI assistant uses the Groq API.

To enable it:

1. Copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml`.
2. Add your Groq API key to the `AI_API_KEY` setting.
3. Restart the Streamlit application.

The AI feature is optional. The main application can still be used without an API key.

**Never upload your real API key to GitHub.**

## Project Structure

```text
CST1510_CW2/
├── app_model/
│   ├── ai.py
│   ├── db.py
│   ├── schema.py
│   ├── users.py
│   ├── records.py
│   └── session.py
├── pages/
│   ├── 1_data.py
│   ├── 2_dashboard.py
│   ├── 3_manage.py
│   └── 4_Ask_AI.py
├── tests/
│   └── test_project.py
├── DATA/
│   └── raw.csv
├── .streamlit/
│   └── secrets.toml.example
├── fetch_data.py
├── load_data.py
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## Data Source

Earthquake data is collected from the [United States Geological Survey (USGS)](https://earthquake.usgs.gov/fdsnws/event/1/).

## Testing

Run the automated tests from the project root:

```bash
python -m pytest
```

The test suite checks user authentication, database operations, data searching and AI functionality without requiring a real AI API call.

## Author

Developed as part of CST1510 Coursework 2 at Middlesex University.

## Acknowledgements

- United States Geological Survey (USGS) for providing earthquake data.
- Streamlit, pandas and the Python community for the tools used in development.
- Generative AI assistance was used during development and debugging.
