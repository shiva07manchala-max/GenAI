Meeting Notes to Action Items Using Structured LLM Outputs
📌 Project Overview
The Meeting Notes to Action Items project is a Generative AI-powered application that converts unstructured meeting discussions into organised and actionable tasks.

The system uses Large Language Models (LLMs) to analyse meeting notes, identify important decisions, extract action items, assign responsible persons and identify deadlines.

Using Structured LLM Outputs, the application converts normal text into structured JSON data, making meeting information easier to understand, manage and track.

The project aims to reduce manual effort, improve productivity and ensure that important meeting responsibilities are not missed.
🎯 Objectives
- Automatically extract action items from meeting notes.
- Identify important decisions and discussion points.
- Identify responsible persons for assigned tasks.
- Extract deadlines and due dates.
- Generate structured JSON outputs using LLMs.
- Support multiple LLM providers.
- Maintain records of LLM requests and responses.
- Monitor response latency, token usage and API performance.
🛠️ Technologies Used
TechnologyPurposePythonCore application developmentGenerative AIIntelligent meeting note processingGoogle Gemini APICloud-based language modelOllamaLocal LLM executionStructured LLM OutputsGenerate organised JSON responsesMongoDBStore LLM execution logsPyMongoPython integration with MongoDBpython-dotenvEnvironment variable managementVS CodeDevelopment environment
⭐ Key Features
- AI-powered meeting notes processing.
- Automatic action item extraction.
- Identification of responsible persons.
- Deadline and task identification.
- Structured JSON generation.
- Multiple LLM provider support.
- Gemini and Ollama integration.
- LLM request and response logging.
- Latency and token usage monitoring.
- Error handling and retry monitoring.
🏗️ System Architecture
flowchart TD
    A[User Meeting Notes] --> B[Python Application]
    B --> C[Prompt Processing]
    C --> D{LLM Provider}
    D --> E[Google Gemini API]
    D --> F[Ollama Local Model]
    E --> G[LLM Response]
    F --> G
    G --> H[Structured JSON Output]
    H --> I[Output Validation]
    I --> J[Action Items]
    B --> K[MongoDB Logging]
⚙️ System Workflow
1. Meeting Notes Input: User provides unstructured meeting notes.
2. Prompt Processing: The application prepares the input for the language model.
3. LLM Processing: Gemini or Ollama processes the meeting notes.
4. Information Extraction: The model identifies tasks, decisions, responsible persons and deadlines.
5. Structured Output: The extracted information is organised into JSON format.
6. Validation: The generated response is checked for the expected structure.
7. Logging: Execution information is stored in MongoDB, where configured.
8. Final Output: Organised action items are presented to the user.
💡 Example
Input
"During the meeting, Shiva will prepare the project presentation by Friday. Sainath will complete the documentation and upload the code to GitHub."
Expected Output
{
  "action_items": [
    {
      "task": "Prepare the project presentation",
      "responsible_person": "Shiva",
      "deadline": "Friday"
    },
    {
      "task": "Complete documentation and upload code to GitHub",
      "responsible_person": "Sainath",
      "deadline": "Not specified"
    }
  ]
}
📂 Project Structure
Meeting-Notes-to-Action-Items/
│
├── main.py
├── llm_client.py
├── test_client.py
├── requirements.txt
├── .env
├── .env.example
│
├── data/
├── results/
├── reports/
│
└── README.md
Note: Update the folder structure according to the actual files in your repository.
🚀 Installation and Setup
1. Clone the Repository
git clone YOUR_GITHUB_REPOSITORY_URL
2. Open the Project Folder
cd Meeting-Notes-to-Action-Items
3. Install Dependencies
pip install -r requirements.txt
4. Configure Environment Variables
Create a .env file and configure the required credentials.
GEMINI_API_KEY=your_gemini_api_key
MONGODB_URI=your_mongodb_connection_string
Keep your API keys and database credentials private. Never upload
