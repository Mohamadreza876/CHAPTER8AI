# Activity 8: AI Integration
## AI Smart Task Analyzer

### 1. Selected AI Feature

**AI Smart Task Analyzer**

The AI Smart Task Analyzer is an intelligent feature designed to help users manage and organize their tasks more efficiently.

It analyzes task information and provides three main recommendations:

- Determines the task priority (low, medium, or high).
- Assigns a suitable category (work, study, personal, or other).
- Suggests practical steps to complete the task.

The user reviews the recommendations before applying them to the task.

### 2. Input Design

The AI system receives the following information:

| Field | Type | Description |
|---|---|---|
| title | String | Task title |
| description | String | Detailed task description |
| dueDate | String | Task deadline (YYYY-MM-DD) |

**Example Input**

```json
{
  "title": "Complete programming assignment",
  "description": "Finish the API security documentation and test the endpoints.",
  "dueDate": "2026-12-30"
}
```

### 3. Prompt Design

The AI system uses the following prompt:

"You are an intelligent task management assistant.

Analyze the task information provided by the user.

Your responsibilities are:

1. Determine the task priority: low, medium, or high.
2. Assign a suitable category: work, study, personal, or other.
3. Suggest 3 to 5 practical steps to complete the task.
4. Explain recommendations using only the information provided.
5. Do not invent missing information.

Return the result in valid JSON format only.

Task Information:
Title: {title}
Description: {description}
Due Date: {dueDate}"

### 4. Output Design

The AI system must return its response in JSON format.

**Expected Output**

```json
{
  "priority": "high",
  "category": "study",
  "suggestedSteps": [
    "Review assignment requirements",
    "Complete the API documentation",
    "Test the API endpoints",
    "Review the final result",
    "Submit the assignment"
  ]
}
```

**Output Fields**

| Field | Type | Description |
|---|---|---|
| priority | String | Recommended task priority |
| category | String | Task category |
| suggestedSteps | Array | Suggested completion steps |

The output must follow the defined JSON structure so the application can process it correctly.

### 5. Output Validation

Before accepting the AI response, the system validates its structure and values.

**Validation Rules**

| Field | Validation Rule |
|---|---|
| priority | Must be low, medium, or high |
| category | Must be work, study, personal, or other |
| suggestedSteps | Must contain 3 to 5 items |
| Each Step | Must be a non-empty string |
| JSON Format | Must be valid JSON |
| Required Fields | All required fields must exist |

**Invalid Output Example**

```json
{
  "priority": "urgent",
  "category": "unknown",
  "suggestedSteps": []
}
```

**Validation Errors**

The example above is rejected because:

- Priority is not an allowed value.
- Category is not an allowed value.
- The suggestedSteps array does not contain the required number of items.

**Validation Process**

1. Receive the AI response.
2. Parse the JSON response.
3. Check all required fields.
4. Validate field types and allowed values.
5. Check the number of suggested steps.
6. Accept valid responses.
7. Reject invalid responses and display an appropriate error message.

### 6. Demo Design

A simple demonstration can be created inside the Task Management application.

**Demo Scenario:**

1. The user opens the task creation page.
2. The user enters a task title, description, and deadline.
3. The user selects the "Analyze Task" option.
4. The AI analyzes the provided information.
5. The application displays the recommended priority, category, and completion steps.
6. The user reviews the suggestions and decides whether to apply them.

**Example Demo Result:**

- Task: Complete programming assignment
- Priority: High
- Category: Study
- Suggested Steps: Review requirements, complete documentation, test the API, and submit the assignment.

### 7. Expected Result

The AI Smart Task Analyzer helps users organize their tasks and understand which activities need more attention.

It provides useful recommendations, reduces the effort required to organize tasks, and helps users plan their work.

The validation system also ensures that AI responses follow the expected format and contain acceptable values.

### 8. Conclusion

This activity demonstrates how Artificial Intelligence can be integrated into a Smart Team Task Manager application.

It defines the selected AI feature, input structure, prompt design, output format, validation rules, and demonstration process.

The combination of AI recommendations and output validation creates a more organized and reliable task management experience.
