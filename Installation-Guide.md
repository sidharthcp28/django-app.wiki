# Installation Guide

Follow these steps to set up the Django App on your local machine:

## Prerequisites
- Python 3.x
- pip (Python package manager)
- Virtual environment tool (e.g., `venv` or `virtualenv`)

## Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/sidharthcp28/django-app.git
   cd django-app

2. Create and activate a virtual environment:
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate

3. Install dependencies:
   pip install -r requirements.txt

4. Apply migrations:
   python manage.py migrate

5. Run the development server:
   python manage.py runserver



