# Python Selenium POM

UI tests for the [Angular practice shop](https://rahulshettyacademy.com/angularpractice/), written in Python with Selenium, pytest and the Page Object Model.

- `tests/test_homepage.py` fills in and submits the home page form with two sets of data.
- `tests/test_e2e.py` adds a product to the cart, checks out and verifies the success message.

When a test fails, `tests/conftest.py` takes a screenshot and adds it to the HTML report.

## Setup

You need Python 3.10 or later and Chrome or Firefox. Selenium downloads the matching driver itself.

```sh
git clone https://github.com/awais-manzoor110/PythonSeleniumPOM.git
cd PythonSeleniumPOM
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\activate`.

## Run

```sh
pytest tests
pytest tests --browser_name firefox
pytest tests --html=report.html
```
