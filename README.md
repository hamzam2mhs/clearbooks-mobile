# ClearBooks Mobile

## Overview
ClearBooks Mobile is the mobile-first client for ClearBooks — a bookkeeping platform
designed for solo service businesses in Canada.

The mobile app is intentionally simple:
- Capture user intent
- Upload receipts and invoices
- Display financial summaries in plain English

The mobile app **does not** perform financial calculations and **does not** decide truth.
All financial logic lives in the backend.

---

## Product Principles

ClearBooks Mobile is built around the following principles:

1. Mobile-first, not desktop-adapted
2. Plain language over accounting jargon
3. Fast daily workflows (under 60 seconds)
4. User confirmation over silent automation
5. Clarity and trust over feature volume

If a feature compromises clarity, it should not ship.

---

## Architectural Rules (Non-Negotiable)

1. The backend is the source of truth for all financial data
2. The mobile app never calculates totals, taxes, or balances
3. The mobile app never mutates historical financial data
4. All financial actions require explicit user confirmation
5. AI suggestions must always be reviewable and rejectable
6. Offline actions must be queued and synced safely

Any change violating these rules must not be merged.

---

## Core Responsibilities

The mobile app is responsible for:

- User authentication
- Onboarding flows (including opening snapshot)
- Manual income and expense entry
- Receipt and invoice uploads
- Confirmation of AI-generated suggestions
- Displaying summaries provided by the backend

The mobile app is **not** responsible for:
- Financial calculations
- Tax logic
- Data reconciliation
- AI decision-making

---

## Supported Users

ClearBooks Mobile supports:

- Solo service business owners
- Canada-based users only (V1)
- One business per user (V1)

Teams, accountants, and multi-business users are out of scope for V1.

---

## Technology Stack

- React Native
- TypeScript
- Backend: ClearBooks API
- State management: Lightweight (keep simple)
- Networking: REST APIs

---

## Environment Mapping

| Branch   | Environment | Purpose                  |
|--------|------------|--------------------------|
| develop | Dev         | Active development       |
| staging | Staging     | Pre-production testing   |
| main    | Production  | App Store builds         |

Environment configuration must never be hard-coded.

---

## Security & Privacy

- No sensitive financial calculations on device
- No receipt files stored unencrypted
- Authentication tokens stored securely
- All communication with backend over HTTPS

---

## Development Guidelines

- Keep screens focused and minimal
- Avoid complex state where possible
- Fail safely (never assume success)
- Surface errors in human language
- Never block the user without explanation

---

## What Not to Build (Yet)

The following are explicitly out of scope for the mobile app:

- Desktop UI parity
- Tax filing
- Payroll features
- Inventory management
- Multi-user access

These may be added in later versions.

---
npm install
npm start
