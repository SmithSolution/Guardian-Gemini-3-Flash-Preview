---
name: 'name: "Guardian AI — Bug Report"'
about: 'description: "Report reproducible defects in Guardian Console, AI behaviour,
  APIs or infrastructure."'
title: security.md
labels: bug, enhancement
assignees: sashasmith-syber
type: Feature

---

name: "Guardian AI — Bug Report"
description: "Report reproducible defects in Guardian Console, AI behaviour, APIs or infrastructure."
title: "[BUG] "
labels:
  - bug

body:
  - type: markdown
    attributes:
      value: |
        ## Guardian Diagnostic Report

        Report reproducible defects with enough technical detail
        to investigate and validate a fix.

        **Security:** Never include API keys, passwords, cookies,
        tokens, authorization headers or private user data.
        Redact logs before submission.
        Report vulnerabilities through private security reporting.

  - type: dropdown
    id: subsystem
    attributes:
      label: Affected subsystem
      options:
        - Guardian AI / Persona behaviour
        - Prompt injection / Instruction hierarchy
        - Conversation context / Memory
        - Gemini API / Safe Bubble
        - Image analysis / Multimodal
        - Speech / Transcription
        - Text-to-Speech
        - Operator authentication / Sessions
        - Dashboard / Telemetry
        - Alerts / Emergency Lockdown
        - CSV Export / Reporting
        - API / Backend
        - Deployment / Infrastructure
        - UI / Browser compatibility
        - Other
    validations:
      required: true

  - type: dropdown
    id: severity
    attributes:
      label: Severity
      options:
        - Critical — Security exposure or service unavailable
        - High — Major functionality broken
        - Medium — Partial functionality impaired
        - Low — Cosmetic or minor issue
    validations:
      required: true

  - type: dropdown
    id: frequency
    attributes:
      label: Reproducibility
      options:
        - Always
        - Frequently
        - Intermittently
        - Once
        - Unable to reproduce
    validations:
      required: true

  - type: textarea
    id: description
    attributes:
      label: Actual behaviour
      description: Describe the defect and any visible error.
      placeholder: What happened?
    validations:
      required: true
      min_length: 20

  - type: textarea
    id: expected
    attributes:
      label: Expected behaviour
      placeholder: What should have happened?
    validations:
      required: true

  - type: textarea
    id: reproduction
    attributes:
      label: Steps to reproduce
      value: |
        1. Open Guardian.
        2. Navigate to ...
        3. Perform ...
        4. Observe ...
    validations:
      required: true
      min_length: 20

  - type: textarea
    id: ai_context
    attributes:
      label: AI / Gemini diagnostic context
      description: Complete for AI-related defects only.
      value: |
        Model / Provider:
        Conversation context:
        Input prompt:
        Actual response:
        Expected response:
    validations:
      required: false

  - type: textarea
    id: diagnostics
    attributes:
      label: Technical diagnostics
      description: Include redacted console errors, API status codes and logs.
      value: |
        Timestamp / Timezone:
        API endpoint:
        HTTP status:
        Error code:
        Browser console:
        Server logs:
    validations:
      required: false

  - type: textarea
    id: environment
    attributes:
      label: Runtime environment
      value: |
        Application version / Commit:
        Deployment: Production / Preview / Local
        OS:
        Browser / Version:
        Node.js version:
        Device:
    validations:
      required: true

  - type: textarea
    id: evidence
    attributes:
      label: Evidence and attachments
      description: Paste links to screenshots, recordings or redacted logs. Attach files using GitHub's normal issue attachment interface.
    validations:
      required: false

  - type: checkboxes
    id: security
    attributes:
      label: Submission validation
      options:
        - label: I checked for duplicate issues.
          required: true
        - label: I removed credentials, secrets and private information.
          required: true
