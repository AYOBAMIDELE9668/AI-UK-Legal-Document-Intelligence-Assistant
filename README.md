# AI-UK-Legal-Document-Intelligence-Assistant
An AI-powered legal document analysis system built with Retrieval-Augmented Generation (RAG), Google Gemini, Sentence Transformers, and ChromaDB.
The system processes UK legal documents, retrieves relevant legal provisions, answers natural-language questions, identifies legal clauses, extracts obligations and deadlines, and generates structured document summaries.

## 1. Project Overview

Legal documents often contain lengthy provisions, complex terminology, statutory obligations, and detailed regulatory requirements.

Finding specific information across multiple legal documents requires considerable time and careful interpretation.

This project explores how Artificial Intelligence and Retrieval-Augmented Generation can improve access to legal information.

The AI UK Legal Document Intelligence Assistant allows users to upload legal documents in PDF format and interact with their contents through natural-language questions.

The system extracts document text, divides it into smaller chunks, generates semantic embeddings, and stores the resulting vectors in ChromaDB.

When a user submits a question, the system retrieves relevant legal passages and sends them to Google Gemini for evidence-grounded response generation.

The assistant also provides document summarisation, clause identification, obligation extraction, and deadline identification.

The initial implementation focuses exclusively on United Kingdom legal materials.

## 2. Project Objectives

The primary objectives are to:

- Develop a multi-document legal RAG system.
- Process UK legal documents in PDF format.
- Extract and organise legal document content.
- Identify relevant legal provisions and clauses.
- Generate semantic embeddings for legal text.
- Store legal knowledge in a vector database.
- Retrieve relevant legal evidence using natural-language queries.
- Generate evidence-grounded responses with Google Gemini.
- Extract contractual and statutory obligations.
- Identify dates, notice periods, and deadlines.
- Generate structured legal document summaries.
- Preserve document filenames and page references.
- Establish a foundation for advanced legal document intelligence.

## 3. Key Features

### 3.1 PDF Legal Document Ingestion

The system accepts legal documents in PDF format.

It uses PyMuPDF to extract text from uploaded documents.

The ingestion process preserves:

- Document filename.
- Page number.
- Extracted text.

This information supports document traceability during retrieval and response generation.

### 3.2 Legal Document Metadata Extraction

The system extracts basic document metadata, including:

- Document title.
- Legislation year.
- Source filename.
- Total page count.
- Extracted character count.

Metadata extraction uses document properties and regular expressions.

### 3.3 Legal Text Cleaning

Legal documents often contain inconsistent spacing, page breaks, and formatting irregularities.

The preprocessing pipeline removes unnecessary whitespace and formatting noise while preserving the extracted legal content.

The original page references remain attached to the processed text.

### 3.4 Legal Section Identification

The system uses pattern matching to identify common legal document structures.

These include:

- Sections.
- Articles.
- Regulations.
- Schedules.
- Parts.
- Numbered provisions.

This provides an initial foundation for more advanced legal clause recognition.

### 3.5 Legal Document Chunking

Large legal documents are divided into smaller text segments for semantic retrieval.

Current chunking configuration:

| Parameter | Value |
|---|---:|
| Chunk size | 700 words |
| Chunk overlap | 120 words |
| Minimum chunk length | 100 characters |

Each chunk retains its source filename, page number, and chunk identifier.

### 3.6 Semantic Legal Search

The system uses Sentence Transformers to generate numerical representations of legal text.

The embedding model is:

`sentence-transformers/all-MiniLM-L6-v2`

Users submit natural-language questions.

The system converts each question into an embedding and retrieves relevant legal passages using vector similarity search.

### 3.7 Vector Database Integration

ChromaDB stores:

- Legal document chunks.
- Numerical embeddings.
- Source filenames.
- Page numbers.
- Chunk identifiers.
- Jurisdiction metadata.

The collection uses cosine distance for similarity retrieval.

### 3.8 AI-Powered Legal Question Answering

Google Gemini 2.5 Flash generates responses using retrieved legal evidence.

The assistant is instructed to:

- Answer using the supplied legal evidence.
- Identify relevant statutory provisions.
- Explain the meaning of retrieved passages.
- Distinguish legal wording from interpretation.
- Reference source filenames and page numbers.
- Identify insufficient evidence.
- Avoid inventing legislation or legal provisions.
- Avoid presenting generated responses as personalised legal advice.

### 3.9 Legal Clause Identification

The system analyses legal text and identifies relevant clause categories.

Current categories include:

- Confidentiality.
- Termination.
- Payment obligations.
- Liability.
- Data protection.
- Employment obligations.
- Equality and discrimination.
- Notice periods.
- Rights and responsibilities.

For each identified category, Gemini is instructed to provide relevant wording, explanations, obligations, and potential issues requiring further review.

### 3.10 Legal Obligations Extraction

The system identifies responsibilities explicitly stated in legal documents.

It extracts:

- Responsible party.
- Required action.
- Relevant conditions.
- Applicable deadlines, where stated.
- Supporting legal wording.
- Evidence limitations.

This feature supports the analysis of statutory duties and contractual responsibilities.

### 3.11 Legal Deadline Extraction

The deadline extraction component identifies dates and time periods mentioned in legal text.

Examples include:

- Notice periods.
- Statutory time limits.
- Contractual deadlines.
- Required action periods.
- Time-sensitive obligations.

The system is instructed not to invent missing dates or calculate legal deadlines without sufficient information.

### 3.12 Legal Document Summarisation

Users can request structured summaries of individual legal documents.

The summary covers:

1. Document purpose.
2. Main legal provisions.
3. Rights created or protected.
4. Duties and obligations.
5. Important deadlines.
6. Parties affected.
7. Relevant limitations.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Google Gemini API | AI response generation |
| Gemini 2.5 Flash | Large language model |
| Sentence Transformers | Semantic embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB | Vector database |
| PyMuPDF | PDF text extraction |
| Pandas | Metadata organisation |
| NumPy | Numerical operations |
| Regular Expressions | Text cleaning and section identification |
| Scikit-learn | Supporting machine learning utilities |

## 5. UK Legal Knowledge Base

The initial knowledge base consists of five UK legal documents.

| Legal Document | Main Subject |
|---|---|
| Employment Rights Act 1996 | Employment rights and responsibilities |
| Equality Act 2010 | Equality and discrimination |
| Data Protection Act 2018 | Personal data protection |
| UK General Data Protection Regulation | Data protection principles and individual rights |
| Landlord and Tenant Act 1985 | Residential landlord and tenant responsibilities |

These documents provide the initial knowledge base for legal retrieval and question answering.

Official legal source:

[UK Legislation](https://www.legislation.gov.uk/)

Other useful official resources:

- [GOV.UK](https://www.gov.uk/)
- [ACAS](https://www.acas.org.uk/)
- [Information Commissioner's Office](https://ico.org.uk/)

Legal provisions can change through amendments and commencement orders. The system should retain the source, version, and effective date of each document where available.

The initial document collection should not be treated as a complete representation of UK law.

## 6. System Architecture

The project follows a Retrieval-Augmented Generation architecture.

```text
              UK LEGAL DOCUMENTS
                       |
                       v
                PDF DOCUMENT UPLOAD
                       |
                       v
                 TEXT EXTRACTION
                    PyMuPDF
                       |
                       v
              METADATA EXTRACTION
                       |
                       v
                LEGAL TEXT CLEANING
                       |
                       v
             LEGAL SECTION IDENTIFICATION
                       |
                       v
                DOCUMENT CHUNKING
                       |
                       v
              SENTENCE TRANSFORMERS
                 EMBEDDING MODEL
                       |
                       v
                    CHROMADB
                 VECTOR DATABASE
                       |
                       v
                USER LEGAL QUESTION
                       |
                       v
                 QUERY EMBEDDING
                       |
                       v
                SEMANTIC RETRIEVAL
                       |
                       v
               RELEVANT LEGAL EVIDENCE
                       |
                       v
                   GEMINI API
                       |
                       v
              LEGAL RESPONSE GENERATION
                       |
                       v
             SOURCE AND PAGE REFERENCES
```

## 7. Project Implementation

The implementation follows a modular development process.

### Stage 1: Environment Setup

Install the required Python libraries in Google Colab.

### Stage 2: Gemini API Configuration

Configure the Gemini API using a securely entered API key.

The API key is entered through `getpass` to avoid displaying it directly in the notebook.

### Stage 3: Legal PDF Upload

Upload the five UK legal documents into the Colab environment.

### Stage 4: PDF Text Extraction

Use PyMuPDF to extract legal text page by page.

Preserve document filenames and page numbers.

### Stage 5: Metadata Extraction

Extract basic document information, including titles, years, page counts, and character counts.

### Stage 6: Legal Text Preprocessing

Clean the extracted text and remove unnecessary formatting irregularities.

### Stage 7: Legal Section Identification

Use regular expressions to identify common legal section markers.

### Stage 8: Legal Document Chunking

Divide the extracted legal text into overlapping chunks.

### Stage 9: Embedding Generation

Use Sentence Transformers to convert the legal text chunks into numerical vectors.

### Stage 10: ChromaDB Integration

Store legal chunks, embeddings, and metadata in a persistent ChromaDB collection.

### Stage 11: Semantic Retrieval

Convert user questions into embeddings and retrieve relevant legal passages.

### Stage 12: Gemini Integration

Pass retrieved legal evidence to Gemini 2.5 Flash for response generation.

### Stage 13: Legal Intelligence Functions

Implement specialised functions for:

- Legal question answering.
- Legal clause identification.
- Obligations extraction.
- Deadline extraction.
- Document summarisation.

## 8. Example Use Cases

The assistant supports several legal document analysis scenarios.

### Employment Law Questions

Example:

"What employment protections are provided by the Employment Rights Act 1996?"

Expected behaviour:

The system retrieves relevant employment provisions and generates an explanation with document references.

### Equality and Discrimination Analysis

Example:

"What protections does the Equality Act 2010 provide against discrimination in employment?"

Expected behaviour:

The system retrieves relevant provisions and explains the protections supported by the uploaded legislation.

### Data Protection Analysis

Example:

"What responsibilities do organisations have under the Data Protection Act 2018?"

Expected behaviour:

The assistant retrieves relevant data protection provisions and explains the responsibilities described in the retrieved evidence.

### UK GDPR Analysis

Example:

"What rights do individuals have under the UK GDPR?"

Expected behaviour:

The system retrieves relevant provisions and provides an evidence-grounded explanation.

### Landlord and Tenant Analysis

Example:

"What responsibilities do landlords have under the Landlord and Tenant Act 1985?"

Expected behaviour:

The system retrieves relevant provisions and explains the responsibilities supported by the uploaded document.

## 9. Example Response Structure

The legal assistant is instructed to organise its responses into the following sections:

```text
DIRECT ANSWER

A clear response to the user's question.

RELEVANT LEGAL PROVISIONS

Relevant provisions retrieved from the uploaded documents.

EXPLANATION

An explanation of the retrieved legal wording.

PRACTICAL IMPLICATIONS

The responsibilities or rights supported by the evidence.

LIMITATIONS

Missing information, uncertainty, or jurisdictional limitations.

SOURCES AND PAGE REFERENCES

Document filenames and corresponding page numbers.
```

## 10. Repository Structure

Recommended GitHub repository organisation:

```text
AI-UK-Legal-Document-Intelligence/
│
├── AI_UK_Legal_Document_Intelligence.ipynb
│
├── README.md
│
├── requirements.txt
│
├── legal_documents/
│   └── README.md
│
├── screenshots/
│   └── README.md
│
├── outputs/
│   └── README.md
│
└── LICENSE
```

Folder descriptions:

| Folder or File | Purpose |
|---|---|
| `AI_UK_Legal_Document_Intelligence.ipynb` | Main project notebook |
| `README.md` | Project documentation |
| `requirements.txt` | Python dependencies |
| `legal_documents/` | Legal source documents, subject to redistribution permissions |
| `screenshots/` | Project screenshots |
| `outputs/` | Example analysis results |
| `LICENSE` | Project licensing information |

Do not upload confidential legal documents, personal information, or copyrighted documents without permission.

## 11. Installation and Setup

### Prerequisites

You need:

- A Google account.
- Google Colab.
- A Gemini API key.
- UK legal documents in PDF format.
- An internet connection.

### Step 1: Clone the Repository

```bash
git clone https://github.com/AYOBAMIDELE9668/AI-UK-Legal-Document-Intelligence.git
```

### Step 2: Open the Notebook

Open the notebook in Google Colab.

### Step 3: Install Dependencies

```python
%pip install -q \
    opentelemetry-api==1.45.2 \
    opentelemetry-sdk==1.45.2 \
    google-genai \
    chromadb \
    sentence-transformers \
    pymupdf \
    pandas \
    numpy \
    ipywidgets \
    scikit-learn
```

The OpenTelemetry pins address the dependency constraints encountered in the development environment. If your environment does not contain the conflicting Google ADK installation, review whether these pins are necessary.

### Step 4: Configure Gemini

```python
from google import genai
from getpass import getpass

GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

Never upload API keys or credentials to GitHub.

### Step 5: Upload Legal Documents

Upload the five legal PDFs through the notebook's file upload function.

### Step 6: Run the Notebook

Execute the notebook cells sequentially.

The pipeline will extract the documents, process their contents, generate embeddings, populate ChromaDB, and initialise the legal intelligence functions.

## 12. Current Implementation Status

The project currently includes the following capabilities:

| Feature | Status |
|---|---|
| PDF document upload | Implemented |
| PDF text extraction | Implemented |
| Document metadata extraction | Implemented |
| Legal text cleaning | Implemented |
| Initial legal section identification | Implemented |
| Legal document chunking | Implemented |
| Sentence Transformer embeddings | Implemented |
| ChromaDB vector storage | Implemented |
| Semantic legal retrieval | Implemented |
| Gemini-powered legal Q&A | Implemented |
| Legal clause identification | Implemented |
| Obligations extraction | Implemented |
| Deadline extraction | Implemented |
| Legal document summarisation | Implemented |
| Contract comparison | Planned |
| Legal risk classification | Planned |
| Structured legal intelligence reports | Planned |
| Streamlit interface | Planned |
| Quantitative RAG evaluation | Planned |

## 13. Current Limitations

### 13.1 Legal Document Coverage

The knowledge base currently contains five legal documents.

The assistant does not have comprehensive knowledge of all UK legislation, regulations, case law, or legal guidance.

### 13.2 Jurisdictional Differences

The United Kingdom has distinct legal systems and territorial variations.

Some legislation applies across the UK, while other provisions apply only to England and Wales, Scotland, or Northern Ireland.

The system does not yet perform comprehensive territorial applicability analysis.

### 13.3 Metadata Extraction

Metadata extraction relies on document properties and regular expressions.

It does not guarantee accurate extraction from every legal document.

### 13.4 Legal Section Identification

The current section-identification method uses regular expressions.

It does not fully understand the structure of every Act, statutory instrument, contract, or regulatory document.

### 13.5 Chunking Strategy

The current chunking method uses word-based segmentation.

It does not fully preserve relationships between sections, subsections, schedules, and cross-referenced provisions.

### 13.6 Retrieval Accuracy

Semantic retrieval depends on the embedding model and the relevance of the stored text chunks.

The system does not yet implement hybrid retrieval or a dedicated reranking model.

### 13.7 Citation Reliability

The system retains source filenames and page numbers.

However, generated citations require verification against the original legal documents.

A retrieved passage does not automatically establish that a provision remains in force or applies to a particular situation.

### 13.8 Legal Interpretation

Gemini generates explanations based on retrieved evidence.

Generated responses require human review, particularly when questions involve legal interpretation, conflicting provisions, amendments, or jurisdictional differences.

## 14. Future Improvements

The following features are planned extensions.

| Feature | Description |
|---|---|
| Contract comparison | Compare two or more contracts and identify differences |
| Legal risk classification | Identify potentially concerning contractual provisions |
| Advanced clause extraction | Recognise clauses using legal-specific NLP techniques |
| Hybrid retrieval | Combine keyword and semantic retrieval |
| Reranking | Improve the relevance of retrieved legal evidence |
| Legal version tracking | Track amendments and effective dates |
| Jurisdiction detection | Identify territorial applicability |
| Citation validation | Verify generated references against source documents |
| Automated legal reports | Generate structured legal analysis reports |
| Streamlit interface | Build an interactive legal document platform |
| RAGAS evaluation | Evaluate retrieval and response quality |
| Multi-document reasoning | Analyse relationships across several legal documents |

## 15. Evaluation Strategy

Future evaluation will measure retrieval quality, response quality, and citation reliability.

### Retrieval Evaluation

Potential metrics:

- Precision@K.
- Recall@K.
- Mean Reciprocal Rank.
- Normalised Discounted Cumulative Gain.

### Generation Evaluation

Potential metrics:

- Faithfulness.
- Answer relevancy.
- Context precision.
- Context recall.

### Citation Evaluation

Evaluate whether:

- The cited document exists.
- The cited page contains the relevant provision.
- The cited wording supports the associated claim.
- The legal provision is applicable to the question.
- The relevant version and effective date have been checked.

### Functional Testing

Test the assistant with questions covering:

- Employment law.
- Equality and discrimination.
- Data protection.
- UK GDPR.
- Landlord and tenant responsibilities.

Compare generated answers with the original legal provisions.

## 16. Skills Demonstrated

This project demonstrates practical experience in:

- Artificial Intelligence Engineering.
- Retrieval-Augmented Generation.
- Large Language Models.
- Natural Language Processing.
- Legal Document Intelligence.
- Semantic Search.
- Vector Databases.
- Text Embeddings.
- PDF Processing.
- Document Understanding.
- Prompt Engineering.
- Information Retrieval.
- Knowledge Extraction.
- AI Automation.
- Python Development.
- Google Gemini API Integration.

## 17. Responsible AI and Legal Considerations

This project is designed as a legal information retrieval and document analysis tool.

It does not replace a qualified solicitor or provide personalised legal advice.

Important safeguards include:

- Responses should remain grounded in retrieved evidence.
- Legal provisions should be checked against current official sources.
- Territorial applicability should be verified.
- Generated interpretations should undergo human review.
- Missing evidence should be acknowledged.
- Confidential legal documents should be handled securely.
- Personal information should not be exposed through logs or public repositories.

## 18. Project Significance

The AI UK Legal Document Intelligence Assistant demonstrates how Retrieval-Augmented Generation can support legal document analysis and information retrieval.

By combining semantic search, vector databases, document processing, and large language models, the system transforms lengthy legal documents into searchable knowledge sources.

The project provides a foundation for advanced legal AI applications involving contract analysis, statutory research, regulatory compliance support, and automated legal document intelligence.

## 19. Author

Anyasi Ayobamidele Peace 

Data Scientist | AI Engineer | Machine Learning Engineer

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

## 20. Licence

This repository is intended for educational, research, and portfolio demonstration purposes.

The project source code should have an appropriate open-source licence.

The legal source documents retain their respective copyright, licensing, and reuse conditions. Check those conditions before redistributing them.
