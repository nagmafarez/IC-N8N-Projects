# Student Handbook Use Case Workflow Documentation

## System Overview:
The system created in n8n automates the process of answering queries related to a student handbook through a Telegram bot. It utilizes Retrieval-Augmented Generation (RAG) to provide relevant responses based on indexed student handbook documents stored in Google Drive. This system allows users (students) to interact with the bot, ask questions, and receive accurate answers based on the content of the handbook.

## Workflow Description
The workflow consists of two main parts:
### Document Processing and Embedding (document upload flow)
Google Drive Trigger: The workflow is activated when a new file is uploaded to a specific folder in Google Drive (where the student handbook documents are stored). This triggers the workflow to process the newly created file.

Download File: Once a new file is detected, it is downloaded for further processing.

Embedding with OpenAI: The downloaded document undergoes embedding using OpenAI's embeddings API. The content is transformed into a vector format, which allows it to be indexed and queried efficiently.

Pinecone Vector Store: The embeddings are stored in Pinecone Vector Store, a database designed to store and retrieve vectors efficiently. This enables fast, accurate searching of content.

Text Splitting: If needed, the document is split into smaller chunks to improve processing efficiency and ensure that the content is manageable for indexing.

### Query Handling via Telegram Bot (telegram bot flow)

Telegram Trigger: When a student sends a message to the Telegram bot, the system is triggered. The bot listens for specific queries related to the student handbook.

AI Agent: The message is processed by the AI agent, which interacts with the OpenAI Chat Model to generate contextually relevant responses. The agent is designed to answer specific questions related to the student handbook.

Memory: The AI agent retains simple memory, allowing it to remember prior interactions and provide consistent, context-aware responses.

Pinecone Vector Store: The agent retrieves relevant information from the Pinecone Vector Store, ensuring that the response is based on the indexed handbook content.

Sending Response: After processing the query and retrieving the relevant content, the bot sends a response back to the user via the Send a Text Message node.

### Prompt Design
Embedding Prompt (Workflow 1): The document is passed through an embedding process, where its textual content is converted into numerical vectors by OpenAI's API. These vectors represent the semantic meaning of the content and are stored for future retrieval.

Query Prompt (Workflow 2): When the student asks a question, the AI agent uses the context from the query and the stored embeddings to generate a relevant response. The agent uses the stored memory to ensure continuity in the conversation and provide precise answers from the indexed student handbook.

### Challenges Faced

Handling Document Variability: Different handbook documents might contain varying structures (e.g., tables, bullet points, and headings), making it challenging to standardize the embedding process for efficient querying.

Query Relevance: Ensuring that the AI agent accurately matches queries with relevant content in the Pinecone Vector Store required fine-tuning of the embeddings and understanding of natural language processing (NLP) techniques.

Bot Interaction Flow: Ensuring smooth interaction between the Telegram bot and the AI agent was crucial for user experience. Handling edge cases such as unclear or ambiguous queries needed careful design and planning.

Performance and Speed: Optimizing the process for faster document retrieval and response generation was necessary to handle large volumes of student queries efficiently.

### Conclusion
This workflow enables seamless and efficient querying of a student handbook through a Telegram bot. By using a RAG-based approach, the system can quickly index and retrieve relevant content from documents stored in Google Drive and deliver accurate, contextually appropriate responses. It offers an automated, user-friendly method for students to access and interact with handbook content in real-time.
