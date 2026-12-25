# WASAP AI

**An AI-powered WhatsApp assistant built with Flask, Groq, and the
official WhatsApp Business Cloud API.**

> Project status: Active development\
> Current environment: Kali Linux\
> Current integration stage: Meta webhook verification and test-event
> delivery

## Overview

WASAP AI is being developed as an intelligent WhatsApp assistant. The
goal is to connect WhatsApp messaging with an AI model so incoming
messages can be processed, understood, and answered through the WhatsApp
platform.

The project includes a local web dashboard for interacting with the
assistant and managing its conversation experience. The longer-term goal
is to evolve it into a reliable, securely hosted application.

## Vision and goals

-   Connect to the official WhatsApp Business Cloud API.
-   Receive incoming WhatsApp message events through a verified webhook.
-   Process message content through Groq-powered AI.
-   Send appropriate AI-generated replies through the WhatsApp API.
-   Maintain useful conversation history and media without accidental
    data loss.
-   Provide a clean dashboard for monitoring and managing the assistant.
-   Prepare the application for secure cloud deployment and dependable
    operation.

## Technology

-   **Python / Flask** --- application and webhook server.
-   **Groq API** --- AI inference.
-   **Meta WhatsApp Business Cloud API** --- WhatsApp messaging
    integration.
-   **SQLite** --- local application data storage.
-   **Kali Linux** --- current development environment.
-   **Cloudflare Tunnel** --- temporary HTTPS access to the local
    webhook during testing.

## Current project status

### Confirmed

-   Flask application runs locally at `http://127.0.0.1:5000`.
-   Meta webhook callback verification has succeeded.
-   The `messages` webhook field is subscribed.
-   A Meta dashboard test webhook reached the Flask `/webhook` endpoint
    and returned HTTP `200`.
-   A local webhook proxy is used to expose only the webhook route
    during tunnel testing.
-   The project has a local dashboard and conversation-history endpoint.

### Still to verify or build

-   Confirm how incoming webhook payloads are queued and processed.
-   Confirm that a real/test incoming message reaches the
    message-processing pipeline.
-   Verify the handoff from incoming messages to Groq.
-   Verify outbound reply delivery through the WhatsApp Cloud API.
-   Improve logging, error handling, retries, and reliability.
-   Complete security and privacy checks before any deployment.
-   Plan and implement secure cloud hosting and persistent storage.

A successful webhook HTTP `200` confirms that the endpoint accepted the
request; it does **not**, by itself, prove that the message was
processed by the AI or that a WhatsApp reply was delivered.

## Development roadmap

1.  **Webhook pipeline** --- inspect and verify event validation,
    queueing, and message processing.
2.  **AI processing** --- confirm incoming messages are passed to Groq
    and responses are handled correctly.
3.  **WhatsApp reply flow** --- test outbound delivery using Meta's
    approved test environment.
4.  **Dashboard and history** --- verify conversation display,
    persistence, and safe history-management behavior.
5.  **Reliability and security** --- add appropriate validation, error
    handling, observability, and tests.
6.  **Deployment preparation** --- define hosting, secrets management,
    backups, and operational requirements.
7.  **Release readiness** --- complete end-to-end tests and document
    setup and maintenance.

## Safety, privacy, and development rules

-   Use Meta's test number and approved test recipients while
    developing.
-   Do not register, migrate, or otherwise alter a personal WhatsApp
    number as part of testing.
-   Keep API tokens, app secrets, verification tokens, and signing
    secrets out of source control, screenshots, logs, and public issues.
-   Store credentials in local environment configuration and provide an
    `.env.example` containing placeholders only.
-   Preserve the existing SQLite database, chat history, and media
    unless a deliberate, backed-up change is approved.
-   Do not expose the dashboard publicly when only the webhook needs
    external access.
-   Do not enable automatic replies or send live messages without an
    explicit, deliberate test decision.
-   Treat webhook test delivery, message processing, AI generation, and
    outbound delivery as separate stages that each need verification.

## Project identity

**Name:** WASAP AI\
**Short description:** An AI-powered WhatsApp assistant.\
**Tagline idea:** *Smarter conversations. Powered by AI.*

The logo and visual identity will be developed separately.

------------------------------------------------------------------------

WASAP AI is under active development. Features described as goals or
roadmap items are not represented as completed until they have been
implemented and tested.
