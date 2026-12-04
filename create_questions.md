# Task: Create Question, Detect Duplicated Questions & Auto-Embed

**Endpoint**: `POST /api/questions`

## 1. API Documentation
- **Method**: `POST`
- **URL**: `/api/questions`
- **Access**: Protected (Requires Bearer Token)
- **Content-Type**: `application/json`
- **Request Body ( initial request)**:
  ```json
  {
    "title": "string (5-255 chars, required)",
    "content": "string (min 10 chars, required)"
    "confirmDuplicate": false
  }  
  ```
  - **Request Body ( After user confirmation)**:
  ```json
  {
    "title": "string (5-255 chars, required)",
    "content": "string (min 10 chars, required)"
    "confirmDuplicate": true
  }
  
  ```
- **Response (200 OK - Potential Duplicates Found)**:
  ```json
  {
    "success": true,
    "duplicateFound": true,
    "message": "Similar questions already exist. Please review them before submitting.",
    "data": [
       {
        "id": 12,
        "questionHash": "a1b2c3d4e5f67890",
        "title": "How do I connect React to Express?",
        "content": "I have a React frontend...",
        "similarity": 0.94
      }
    ]
  }
 
  ```
- **Response (201 Created - No Duplicates Found)**:
  ```json
  {
    "success": true,
    "duplicateFound": false,
    "message": "Question posted successfully.",
    "data": {
      "id": 1,
      "questionHash": "a1b2c3d4e5f67890",
      "title": "How do I connect React to Express?",
      "content": "I have a React frontend...",
      "userId": 1
    }
  }
  ```

## 2. Instructions
1. Create a validation schema `createQuestionValidation` in `question.validation.js` using `express-validator` to ensure `title` and `content` are provided and meet length requirements.
2. Implement `createQuestionController` in `question.controller.js` to extract data from `req.body` and the user ID from `req.user`.
3. In question.service.js, write `checkQuestionDuplicationServicer` to :
    - Check the potential of having a similar question for the submitted question
    - Confirm duplication of the question, if any
    - Return the similar questions that already exist in the question database for user review
4. In `question.service.js`, write `createQuestionWithVectorService` to:
   - Generate a unique 16-character `questionHash`.
   - Insert the question into the `questions` table using `safeExecute`.
   - Call Gemini API to generate vector embeddings for the question title.
   - Store the vector in the `question_vectors` table.

## 3. Logic & Git Instructions
### Logic Steps
1. **Validate Input**: Check title (5-255 chars) and content (min 10 chars).
2. **Check duplicate**: Check if there are similar questions (similarity 90%)
3. **Generate Hash**: Create a random 16-hex character string.
4. **Database Insert**: Insert into `questions` table and retrieve the inserted ID.
5. **Vector Embedding**: Request a vector embedding from Gemini AI (`taskType: 'RETRIEVAL_DOCUMENT'`).
6. **Store Vector**: Save the vector to `question_vectors`. If embedding fails, save it with `status: 'failed'`.

### Git Workflow
```bash
git checkout main
git pull origin main
git checkout -b feature/T-09-create-question
# Make your changes
git add .
git commit -m "[T-09] Implement POST /api/questions and vector embedding"
git push origin feature/T-09-create-question
# Open a Pull Request on GitHub
```

## 4. Logic Diagram
```mermaid
flowchart TD
   A["Client Request POST /api/questions"] --> B{"Validation Passed?"}
    B -- No --> C["Return 400 Bad Request"]
    B -- Yes --> D["Generate Embedding via Existing Gemini Service"]
    D -- Failure --> J["Generate 16-char Hash"]
    D -- Success --> E["Retrieve Existing Ready Vectors"]
    E --> F["Calculate Cosine Similarity"]
    F --> G{"Similar Questions Found?"}

    G -- No --> J["Generate 16-char Hash"]
    G -- Yes --> H{"confirmDuplicate = true?"}

    H -- No --> I["Return Top 5 Similar Questions"]
    I --> K["User Reviews Suggestions"]
    K --> L{"Submit Anyway?"}
    L -- No --> M["Open Existing Discussion"]
    L -- Yes --> N["Resubmit with Confirmation"]
    N --> J

    H -- Yes --> J
    J --> O["Insert into questions Table"]
    O --> P{"Vector generated?"}
    P -- Yes --> Q["Store Vector in DB with 'ready' status"]
    P -- No --> R["Store Vector in DB with 'failed' status"]
    Q --> S["Return 201 Created"]
    R --> S
```
