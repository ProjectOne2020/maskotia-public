<div align="center">
  
  # 🐾 MaskotIA - Animal Health Operating Ecosystem
  
  **A Fullstack B2B2C Infrastructure for Clinics, Pet Owners, and Veterinary Services powered by Deterministic AI.**

  [![Next.js](https://img.shields.io/badge/Next.js-16.2.4-black?logo=next.js)](https://nextjs.org/)
  [![React](https://img.shields.io/badge/React-19.2.4-blue?logo=react)](https://react.dev/)
  [![Supabase](https://img.shields.io/badge/Supabase-RLS_Secured-green?logo=supabase)](https://supabase.com/)
  [![Llama 3.3](https://img.shields.io/badge/AI-Llama_3.3_via_Groq-orange)](#)
  [![Stripe Connect](https://img.shields.io/badge/Payments-Stripe_Connect-indigo?logo=stripe)](https://stripe.com/)
  [![Facturapi](https://img.shields.io/badge/Billing-Facturapi_CFDI-yellow)](#)

  <br />

  [🌐 Visit Official MaskotIA](https://maskotia.com)

  🌐 *Leer en [Español](README.md)*

</div>

---

## 📑 Architecture Index
1. [The Ecosystem Vision](#-the-ecosystem-vision)
2. [Advanced Clinical Management (B2B Core)](#-advanced-clinical-management-b2b-core)
3. [The Pet Owner Ecosystem (B2C)](#-the-pet-owner-ecosystem-b2c)
4. [Marketplace, Caregivers & Adoptions](#-marketplace-caregivers--adopciones)
5. [Business Model (The Freemium Lock)](#-business-model-the-freemium-lock)
6. [Tech Stack & Security](#-tech-stack--security)

---

## 🚀 The Ecosystem Vision

MaskotIA transcends traditional management software. It is a three-pronged environment:
- **For Clinics (B2B):** Extreme automation with AI, electronic billing, and multi-branch management.
- **For Pet Owners (B2C):** A gamified, interactive, and portable medical history.
- **For Third Parties (P2P):** A marketplace for sellers, dog walkers, and adoptions featuring financial escrow.

Designed under a **Freemium B2B2C strategy**, the software is distributed for free to independent veterinarians, automatically acquiring thousands of pet owners at a Customer Acquisition Cost (CAC) of $0.

---

## 🏥 Advanced Clinical Management (B2B Core)

The B2B core automates daily operations, reducing administrative burden to zero.

*   **VetVoice & Smart SOAP:** The veterinarian dictates the consultation using the *Web Speech API* (local processing without compromising privacy). The AI (Llama 3.3 via Groq) structures the raw text into the universal medical SOAP format.
*   **Deterministic Clinical Safety (The Guardian):** Before saving, a hardcoded rules engine evaluates the extracted dosage, breed (e.g., Ivermectin alert for MDR1 mutation), species, and reproductive status. Detected risks block the UI and demand an immutable audit signature (`clinical_overrides`).
*   **Multi-Branch & Team Management:** `clinic_admin` accounts can create branches (`child_orgs`), unify inventories, and assign granular permissions (`vet`, `assistant`) secured by RLS validations.
*   **Smart Inventory & Restocking:** Expiration control with automated *Cron jobs* that send Push alerts 30, 15, 7, and 1 days before expiration. Includes direct B2B quoting with laboratories.
*   **Tax Compliance (Automated Billing):** Native integration with **Facturapi** (Mexico) to issue CFDI 4.0 invoices instantly (SAT 85121600). Automated fallback to Alegra/Siigo for Colombia.

---

## 📱 The Pet Owner Ecosystem (B2C)

The pet owner experience is optimized for retention and preventive care.

*   **Medical Timeline & Health Score:** Clinical history translates into a visual *Timeline* (Consultations 🩺, Vaccines 💉). A proprietary widget calculates a gamified health index (`health_score`).
*   **AI-Assisted Clinical Triage:** In emergencies, the owner inputs symptoms, and the LLM evaluates the pet's context, returning one of four urgency levels and suggesting the scheduling of a video consultation.
*   **PetVoice (Animated Diary):** Using Llama-3.1-8b, the system generates empathetic first-person messages from the pet's perspective (e.g., *"Don't forget my vaccine, I want to stay strong"*), using positive psychological reinforcement to ensure medical compliance.
*   **Immutable Cryptographic Prescriptions:** Prescription PDFs include a QR code signed with HMAC-SHA256, delivered asynchronously via Email and Push Notifications (PWA Service Worker).
*   **Cron Prevention Engine:** Automated tasks evaluate vaccination schedules daily. They trigger push notifications 8 days before expiration or based on life stages (e.g., puppy protocols).
*   **MCP Connector (Model Context Protocol):** Direct integration with ChatGPT Plus and Claude so pet owners can check their pets' health status directly from their favorite conversational assistants.

---

## 🛒 Marketplace, Caregivers & Adoptions

An internal P2P economy operating with the highest financial standards.

*   **Dynamic Marketplace (Stripe Connect):** Allows multiple clinics and sellers to list products. The unified cart processes payments, instantly splitting funds (Platform charges) and triggering webhooks to settle B2C orders.
*   **P2P Caregivers with Escrow:** Owners can book dog walkers. To protect the user, payments use Stripe's manual capture (`capture_method: 'manual'`). MaskotIA holds the commission (15%) and releases the payment to the caregiver only when the service is marked as completed.
*   **Tinder-Style Adoptions:** Fluid UI based on *swipes*. The algorithm cross-references animal behavioral data (energy, cohabitation) with the user profile to generate a `matchScore`.
*   **Visibility Monetization:** Clinics can pay a $5 USD fee (via Stripe webhooks) to boost a pet for adoption, keeping them at the top of the *feed* for 7 days.

---

## 💼 Business Model (The Freemium Lock)

The architecture adheres to the `<LockedFeature>` pattern to organically scale monetization by displaying opaque features in lower tiers.

*   **Vet Solo ($0 / Free Forever):** Massive acquisition. Unlimited use of records, appointments, and 30 monthly SOAP dictations.
*   **Clinic Pro ($29/month):** Unlimited AI dictation, lab uploads, QR authenticity code on prescriptions, telemedicine, and automated push reminders.
*   **Clinic Premium ($59-$149/month):** Automated electronic billing (CFDI), conversational AI for clinic WhatsApp, epidemiological heat maps (SaaS Data), and White-labeling.

---

## 🔐 Tech Stack & Security

The ecosystem runs on a *Serverless* topology designed for massive concurrency and strict privacy.

*   **Fullstack Core:** Next.js 16.2 App Router, React 19.2.4, and Tailwind CSS 4.0.
*   **Database & Auth:** Supabase (PostgreSQL). Ironclad implementation of **Row Level Security (RLS)**. Cross-access is only permitted through *Remote Procedure Calls* (RPC) for atomic medical transactions.
*   **Security & Privileged Access:** Middlewares with `x-internal-secret` for Server-to-Server endpoints, mandatory TOTP (MFA) Authentication, and strict bypass roles using Supabase Service-Role only in secure environments.
*   **AI & Inference:** Integrated Groq-sdk with Llama 3.3 (70B) models for ultra-fast processing and multimodal analysis (OCR) in lab exams.
*   **Observability:** Deep integration with Sentry for real-time error tracking and Leaflet/React-Simple-Maps for epidemiological visualization.

---

## 👤 Architecture & Leadership

**MaskotIA** is an End-to-End project designed, developed, marketed, and deployed by:

**Alejandro Gutiérrez**  
*Software Architect | Solo Founder | Creator of the PoHI Protocol*  
Specialized in building massive ecosystems, asymmetric business models, and deterministic logic in AI.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/tu-perfil-aqui/)
