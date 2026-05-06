# Sales Performance & Asset Tracker

A high-level Django application for tracking sales velocity and asset turnover.

## Setup

1.  **Clone the repository.**
2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
4.  **Run migrations:**
    ```bash
    python manage.py migrate
    ```
5.  **Start the development server:**
    ```bash
    python manage.py runserver
    ```

## Project Structure

- `core/`: Project configuration (settings, urls, wsgi).
- `analytics/`: Main application logic for the dashboard and data processing.
- `analytics/templates/analytics/dashboard.html`: The modern dashboard UI.

## Features

- **Modern Dashboard:** Built with Tailwind CSS and Chart.js.
- **Drag & Drop Upload:** Easy Excel/CSV import (UI Placeholder).
- **AI Recommendations:** Highlights focus areas for sales teams.
