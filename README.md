# Personal Portfolio Website

A personal portfolio website built with Django to showcase my projects, skills, and contact information. The website is designed as a single-page application with a clean and responsive layout.

## Features

- Home section with profile and introduction
- Projects section showcasing personal projects
- Contact section with social and professional links
- Responsive navigation bar
- Custom styling using CSS
- Built using Django templates and static files

## Technologies Used

- Python 3
- Django
- HTML5
- CSS3

## Project Structure

```
portfolio/
│
├── config/
├── pages/
│   ├── static/
│   │   ├── css/
│   │   └── img/
│   ├── templates/
│   ├── views.py
│   ├── urls.py
│   └── tests.py
│
├── manage.py
├── requirements.txt
└── README.md
```

## Sections

### Home

Displays:

- Profile picture
- Name
- Short introduction

### Projects

Showcases selected personal projects with:

- Project title
- Brief description
- GitHub repository link

### Contact

Provides links to:

- Email
- LinkedIn
- GitHub

## How to Run

1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/portfolio.git
```

2. Navigate to the project directory

```bash
cd portfolio
```

3. Create and activate a virtual environment

```bash
python -m venv venv
```

4. Install the dependencies

```bash
pip install -r requirements.txt
```

5. Apply migrations

```bash
python manage.py migrate
```

6. Start the development server

```bash
python manage.py runserver
```

7. Open your browser and visit

```
http://127.0.0.1:8000/
```

## Future Improvements

- Add a downloadable resume
- Add project filtering
- Integrate a contact form
- Improve animations and accessibility
- Deploy with a custom domain

## Author

**Shivam Ghatwari**

- GitHub: https://github.com/GhatwariShivam
- LinkedIn: https://linkedin.com/in/shivam-ghatwari