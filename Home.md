
<img width="235" height="123" alt="phishing attacks" src="https://github.com/user-attachments/assets/8698fc6f-b685-4f8d-b919-d76dbb1eadcd" />


# Phishing Email Checker

## What if you had a cybersecurity expert read your emails before you did?

Phishing is one of the most common ways hackers steal credentials or infect computers. They don't break in through the firewall; they trick you into opening the door yourself.

But not every email that sounds urgent is a scam. People forget passwords, managers send urgent requests, and legitimate systems sometimes need you to verify your account.

This project is a **dual-layer security tool** built in Java that reads an email and classifies it as **Safe**, **Suspicious**, or **Phishing**. It also explains *why* it reached that decision.

## The Dual-Layer Approach

Most basic spam filters look for suspicious words or patterns. However, phishing emails can also rely on manipulation and social engineering. I built this application with two distinct layers of analysis:

1. **Layer 1: The Rule Engine:** A deterministic scanner that looks for common phishing indicators, such as urgent language, suspicious links and requests for sensitive information. It assigns a risk score based on the rules triggered.
2. **Layer 2: The AI Context Simulation:** A simulated AI layer designed to represent a context-aware analysis of the email, including its tone and potential manipulation tactics. It provides a secondary verdict without making a live API call to an external AI model.

By combining these two layers, the application demonstrates how rule-based detection and context-oriented analysis can contribute to a phishing assessment.

## What it Detects

The application looks for several indicators of phishing:

- **Urgent/Threatening Language:** Words like "URGENT", "Immediately", or "Account Suspended".
- **Sensitive Information Requests:** Asking for passwords, PINs, or credit card details.
- **Generic Greetings:** Starting with "Dear Customer" instead of addressing the recipient by name.
- **Insecure Links:** Using `http://` instead of `https://`.
- **Hidden Destinations:** Using URL shorteners like `bit.ly` to obscure the destination website.

## How it Works (The Flow)

1. The application reads a raw email from a text file.
2. **Layer 1** scans the email, calculates a risk score and generates a preliminary verdict.
3. **Layer 2** analyses the email context through the simulated AI logic and produces a secondary verdict.
4. The application combines both verdicts. If either layer classifies the email as **Phishing**, the final verdict is **Phishing**.

## The Tech Stack

- **Language:** Java.
- **Architecture:** Object-Oriented, with separate classes for file reading (`Main`), rule-based detection (`RuleChecker`) and simulated AI analysis (`LLMChecker`).
- **Tools:** Apache NetBeans and Maven.

## Ready to dig in?

Use the sidebar to explore the technical documentation:

- **Architecture & Project Structure** (How the code is organised)
- **Detection Logic & Scoring** (How the rules work)
- **Testing & Edge Cases** (How I evaluated the application)
