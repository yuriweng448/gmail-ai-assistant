# Architecture

## Planned flow

```text
Gmail API
   ↓
Thread reader
   ↓
Content cleaning and event detection
   ↓
Conversation sampling
   ↓
Restricted AI classifier
   ↓
Schema and allowlist validation
   ↓
Gmail label application
   ↓
Weekly summary and audit log
```

## Planned modules

```text
src/
├── gmail/       Gmail authentication, reading and label operations
├── sampling/    First/last-message sampling and event detection
├── ai/          AI provider and structured classification
├── security/    Validation, allowlists and untrusted-input handling
├── summary/     Weekly summary generation
└── config/      Runtime configuration
```

The AI layer does not receive Gmail credentials and cannot choose arbitrary Gmail actions.
