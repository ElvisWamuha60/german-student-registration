# German Student Registration System

An automated German tutoring student registration system built using n8n and integrated with a personal portfolio website.

## Project Overview

This project allows prospective German students to register for online German lessons directly through a portfolio website. The registration process is automated using n8n workflows.

## Features

- Online student registration through a website.
- Automated collection of student details.
- Google Sheets integration for storing registrations.
- Automated welcome emails generated using AI.
- Email notifications to the tutor when a student registers.
- Registration attempt limit of three submissions per email address.
- Automatic rejection email when the registration limit is reached.

## Technologies Used

- n8n – Workflow automation.
- Google Sheets – Registration database.
- Gmail – Automated email communication.
- Google Gemini AI – Personalized welcome emails.
- Webhooks – Website-to-workflow integration.
- HTML, CSS and JavaScript – Portfolio integration.

## How It Works

1. A student opens the registration form on the portfolio website.
2. The website sends registration details to an n8n webhook.
3. n8n checks the student's previous registration attempts.
4. If eligible, the details are saved in Google Sheets.
5. The tutor receives an email notification.
6. The student receives an AI-generated welcome email.
7. If the registration limit is reached, the student receives a notification.

## What I Learned

- Building automated workflows using n8n.
- Integrating websites with webhooks.
- Connecting Google Sheets and Gmail.
- Using AI to generate personalized emails.
- Implementing registration limits.
- Automating real-world administrative processes.

## Author

**Elvis Wamuha**

Computer Science Student | Automation Enthusiast
