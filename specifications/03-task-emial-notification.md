## Task 3 – Email Notification with Template Support

### Description

Implement a frontend notification flow that allows the user to send an email from the web application.

The UI should allow the user to enter recipient-related data and message-related data, then trigger a backend endpoint that sends the email. The message must support simple template placeholders, for example product name, SKU, or custom input values.

This task is frontend-focused, but the integration must work with the real backend API.

### Acceptance Criteria

- User can open a notification form from the UI
- User can enter the required notification data
- User can use a predefined message template with placeholder values
- Placeholder values are replaced correctly before sending or by backend processing
- Frontend calls the backend endpoint successfully
- User receives clear success or error feedback after send attempt

### Definition of Done

- Notification form implemented
- Template-based message input implemented
- Backend API integration working
- Success and error states handled in the UI
- Flow is testable end-to-end from frontend action to backend request
