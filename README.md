# Rejoy Engineering Take-Home Assignment
## Build an AI-Powered PDF RAG Application

**Time expectation:** 3–4 hours  
**Framework:** Next.js  
**AI coding tools:** CoderBaba (https://coderbaba.si/ ) is encouraged.  
**Submission:** GitHub repository + live deployment +  Full Development Process Recording 

### 1. Problem Statement

Build a simple AI-powered application that allows users to upload PDF documents and ask questions about their contents.

The application should use Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate accurate answers using an LLM.

For example:
- Upload a medical research paper or clinical guidelines PDF.
- Ask: "What are the main findings of this research?"
- Ask: "What dosage does the document recommend?"
- Receive an answer with citations referencing the original PDF and page numbers.
- Ask a question that is not covered in the document and have the system acknowledge that it cannot find the answer.

### 2. Functional Requirements

**A. PDF Upload and Processing**
- Allow users to upload one or more PDF documents.
- Extract text from uploaded PDFs.
- Split extracted text into appropriate chunks.
- Preserve metadata, including document name and page number.

**B. Embeddings and Vector Database**
- Generate embeddings for document chunks.
- Store embeddings in a vector database.
- Support semantic similarity search.
- Support querying across multiple uploaded documents.

**C. Question Answering**
- Provide a chat interface where users can ask questions.
- Retrieve relevant document chunks based on the user's question.
- Pass retrieved context to an LLM to generate an answer.
- Ensure answers are grounded in the uploaded documents.
- If the answer cannot be found in the documents, explicitly say so rather than hallucinating.

**D. Citations and Sources**
- Every answer should include references to its sources.
- Show the PDF filename and page number.
- Ideally, allow users to navigate to the relevant page in the original PDF.

**E. User Interface**
- Build a clean, intuitive interface using Next.js.
- Include PDF upload functionality.
- Display a list of uploaded documents.
- Provide a chat interface for asking questions.
- Display answers alongside their corresponding citations.

### 3. Technology Stack

**Next.js is required for the application.**

You are free to choose the rest of the technology stack, including the LLM provider, embedding model, PDF processing library and vector database.

Here are some suggested tools and resources:

**AI Coding Tools**
- [CoderBaba](https://coderbaba.si/)

**Deployment**
- [Vercel]
- [Netlify]


### 4. AI-Assisted Development

This is an AI-assisted coding assessment.

We encourage you to use [CoderBaba](https://coderbaba.si/) to build the application.

We are interested in how effectively you:
- Break down the problem.
- Use AI tools to accelerate development.
- Review and validate AI-generated code.
- Debug issues and make engineering decisions.
- Deliver a working application.

Please include a short explanation of how you used AI tools and any important engineering decisions you made.

### 5. Submission Instructions

Please submit all the following:

**1. GitHub Repository**
- Upload your complete source code to your own GitHub repository.
- Make the repository public, or share access with us if you prefer to keep it private.
- Include a README with setup and execution instructions.
- Include sample PDF documents required to test the application.

**2. Live Deployment**
- Deploy your Next.js application using either Vercel or Netlify.
- Ensure the deployed application is accessible and functional.
- Configure required environment variables securely through the hosting provider.
- Do not expose API keys or secrets in your source code.

**3. Full Development Process Recording (Mandatory)**

Record your screen throughout the entire development process, starting from the initial setup until the application is completed.

The recording should capture:
- Initial project setup and understanding of the assignment.
- How you approach and break down the problem.
- Your use of CoderBaba AI coding tool.
- Prompts and interactions with AI coding assistants.
- Implementation and debugging process.
- Testing and validation of the RAG pipeline.
- Final application walkthrough.

Please share the complete, unedited recording through Google Drive, Loom or another accessible platform.

**Important:** The purpose of this recording is to understand your engineering approach, problem-solving ability and how effectively you work with AI coding tools. We are interested in the development process, not just the final output.

**4. Share Your Submission**

Please send us:
- GitHub repository URL.
- Live application URL.
- Full development process recording URL.
- Brief explanation of your architecture and RAG pipeline.
- Example questions we can use to test the application.
- Short explanation of how you used AI coding tools.

Please ensure all links are accessible to our engineering team.

### 6. Evaluation Criteria

We will evaluate your submission based on:

- Functionality and completeness.
- Quality of PDF processing and document retrieval.
- Accuracy and relevance of generated answers.
- Correctness of citations and source references.
- Code quality and software architecture.
- Error handling and testing.
- User experience and usability.
- Effective use of AI coding tools.

**Important:** We value a working, well-engineered solution over unnecessary complexity. You do not need to build a production-grade application.

We look forward to seeing what you build!
