###  Smart Git Commit Expert

An intelligent agent that generates high-quality, Conventional Commits compliant commit messages by combining code diffs with contextual intent.

####  Features

- **Context-Aware Generation:** Synthesizes business intent (from chat/docs) with technical implementation (Git Diff) to create precise descriptions.
- **Strict Compliance:** Adheres to Conventional Commits 1.0.0 specifications (`feat`, `fix`, `refactor`, etc.).
- **Smart Constraints:**
    - **Privacy Protection:** Automatically detects and hides sensitive information (API keys, passwords) in diffs.
    - **Length Control:** Ensures the subject line (Header) stays within 72 characters.
    - **Language Consistency:** Defaults to generating commit messages in English (or Chinese based on configuration).
- **Automated Workflow:** Supports detection of breaking changes and automated changelog generation.

#### ️ How It Works

1. **Intent Recognition:** Analyzes user requirements or conversation history to understand the "Why".
2. **Diff Analysis:** Scans code changes to understand the "What".
3. **Message Generation:** Constructs a standardized commit message combining both aspects.

####  Example

**Input Context:** "I just implemented the user login feature, added the `/api/login` endpoint, and added the login form on the frontend."

**Generated Commit:**

```text
feat(auth): implement user login and frontend form

- Add /api/login endpoint to handle user credentials
- Add login page and form validation logic on frontend
- Integrate JWT authentication mechanism
```

####  License

MIT

