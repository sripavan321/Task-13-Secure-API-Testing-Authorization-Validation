# Task-13-Secure-API-Testing-Authorization-Validation
Validate Authentication Mechanisms
Verify that only authenticated users can access protected endpoints by testing tokens, API keys, and login credentials. Ensure unauthorized or invalid users receive proper error responses (e.g., 401 Unauthorized).

Test Authorization Controls (Access Levels)
Confirm that users can only access resources permitted to their roles. Modify resource IDs and user parameters to detect Broken Object Level Authorization (IDOR) or privilege escalation issues.

Perform Security Negative Testing
Send malformed inputs, remove authentication headers, and execute rapid repeated requests to identify weaknesses such as broken authentication, poor input validation, or missing rate limiting.

Review Error Handling & Response Codes
Analyze HTTP status codes and error messages to ensure the API does not expose sensitive information (e.g., stack traces or database errors) and properly enforces secure error handling practices.
