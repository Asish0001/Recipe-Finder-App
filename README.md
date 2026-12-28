# Recipe Finder

**Recipe Finder** is a web app that helps you discover recipes you can make using the ingredients you already have. Powered by the Spoonacular API, it suggests real meals and shows what you're missing to complete each dish — no guessing, no waste.

---

## Features

-  Add ingredients from your kitchen
-  Discover real recipes that match
-  See what ingredients you're missing per recipe
-  Expand/collapse long instructions with “Show More”
-  Clean, mobile-friendly interface
-  Highlights missing ingredients

---

##  Screenshots

![Dashboard](screenshots/dashboard.png)
![Add Page](screenshots/add.png)
![Results Page](screenshots/results.png)

---

##  Built With

- **Flask** (Python backend)
- **Jinja2** (HTML templating)
- **HTML / CSS / JavaScript**
- **Spoonacular API**

---

###  Installation

```bash
git clone https://github.com/Asish0001/Recipe-Finder-App.git
cd Recipe-Finder-App
pip install -r requirements.txt
```

### Configuration

The app reads its keys from a `.env` file, which Git ignores.

1. Copy `.env.example` to `.env`.
2. Set `SPOONACULAR_API_KEY` to your key from the Spoonacular console.
3. Set `FLASK_SECRET_KEY` to a random value: `python -c "import secrets; print(secrets.token_hex(32))"`

### Run

```bash
python app.py
```
