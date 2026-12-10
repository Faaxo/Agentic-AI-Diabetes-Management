
An Agentic AI System for Personalized Diabetes Management and Healthcare Recommendations

Project Overview

This undergraduate Final Year Project explores the application of Artificial Intelligence in personalized diabetes management.

It combines Machine Learning and Retrieval-Augmented Generation (RAG) to predict diabetes type and provide relevant healthcare information and recommendations using a diabetes-focused knowledge base.

The project demonstrates how AI-based approaches can support access to personalized health information and help users better understand diabetes management.

Technologies Used

- Python
- Scikit-learn
- Pandas and NumPy
- Matplotlib and Seaborn
- Sentence Transformers
- FAISS
- PyPDF
- Google Gemini
- Tkinter

How the System Works

The system combines machine learning-based diabetes prediction with retrieval-based healthcare information and recommendations.

Diabetes Prediction

Machine learning models analyze patient-related input data to predict the diabetes type.

The project explores four classification algorithms:

- Logistic Regression
- Decision Tree
- Gaussian Naive Bayes
- Random Forest

Knowledge Retrieval and Recommendations

The RAG component retrieves relevant information from a diabetes-focused knowledge base.

The process involves:

1. Extracting information from knowledge documents.
2. Generating text embeddings using Sentence Transformers.
3. Storing and searching information using FAISS.
4. Providing the retrieved context to Google Gemini to generate responses and recommendations.

Project Structure

The repository contains three main directories:

- data: Contains the dataset and supporting project results.
- Domain knowledge: Contains PDF documents covering diabetes-related healthcare, nutrition, blood pressure management, and physical activity guidelines.
- notebooks: Contains Jupyter notebooks for data preprocessing, descriptive statistics, diabetes prediction, and RAG implementation.

The repository also includes the README file, requirements file, and Git ignore configuration.

Installation and Setup

Step 1: Clone the Repository

```bash
git clone https://github.com/Faaxo/Agentic-AI-Diabetes-Management.git
```

Step 2: Navigate to the Project Directory

```bash
cd Agentic-AI-Diabetes-Management
```

Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Step 4: Activate the Virtual Environment (Windows)

```bash
venv\Scripts\activate
```

Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required notebook from the notebooks directory.

Google Gemini API Configuration

The RAG component uses Google Gemini to generate responses based on retrieved information. A valid Gemini API key is required for this functionality.

For Windows PowerShell, configure your API key using:

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

Launch Jupyter Notebook from the same PowerShell session.

Replace YOUR_API_KEY with your own Gemini API key. For security, store the key as an environment variable rather than directly in the source code.

Running the Project

1. Clone the repository and install the required dependencies.
2. Ensure the dataset and domain knowledge documents are available in their respective directories.
3. Configure the Gemini API key for RAG functionality.
4. Open the relevant notebook from the notebooks directory.
5. Run the notebook cells to initialize and use the system.

Project Limitations

- The project focuses specifically on diabetes rather than covering all diseases.
- The quality of retrieved information and generated recommendations depends on the available knowledge documents and underlying models.
- The system is a prototype and has not been established as a clinically validated medical tool.

Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical advice, diagnosis, or treatment. Users should consult qualified healthcare professionals for medical decisions.

Author

Faiza Salam

BS Computer Science Graduate
Government Post Graduate Jahanzeb College, Swat
