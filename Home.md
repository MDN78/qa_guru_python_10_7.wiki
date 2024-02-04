Welcome to the qa_guru_python_10_7 wiki!

# Полезные ссылки:

[Функция open()](https://docs-python.ru/tutorial/vstroennye-funktsii-interpretatora-python/funktsija-open/)

[Функция pypdf](https://pypdf.readthedocs.io/en/latest/)

[openpyXl](https://openpyxl.readthedocs.io/en/stable/)

[Module csv](https://docs-python.ru/standart-library/modul-csv-python/)

[Module zipfile](https://docs-python.ru/standart-library/modul-zipfile-python/)

[Общие манипуляции с путями os.path](https://runebook.dev/ru/docs/python/library/os.path)

[pathlib vs os,path](https://docs-python.ru/standart-library/modul-pathlib-python/modul-pathlib-vs-moduljam-os-os-path/)

## Download files

~~~
import time

import requests
from selene import browser
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

# download with api
url = "https://raw.githubusercontent.com/pytest-dev/pytest/main/doc/en/img/pytest_logo_curves.svg"

response = requests.get(url)
content = response.content

with open("new_image.svg", 'wb') as file:
    file.write(content)

# download with selenium webdriver
download_button = '[data-testid="download-raw-button"]'
browser_url = "https://github.com/pytest-dev/pytest/blob/main/README.rst"

options = webdriver.ChromeOptions()
prefs = {
    "download.default_directory": "/Users/kot/GitHubProjects/qa-guru/qa_guru_python_10_7/tmp",
    "download.prompt_for_download": False
}
options.add_experimental_option("prefs", prefs)

driver_binary_path = ChromeDriverManager().install()
# service = Service(driver_binary_path, options=options)
driver = webdriver.Chrome(service=Service(driver_binary_path), options=options)
browser.config.driver = driver

browser.open(browser_url)
browser.element(download_button).click()
time.sleep(4)

with open("tmp/README.rst") as file:
    assert "framework makes it easy to write small tests" in file.read()
~~~

## Exel

```
from xlrd import open_workbook

reader = open_workbook("resources/file_example_XLS_10.xls")

sheet = reader.sheet_by_index(0)
print(sheet.nrows)
print(sheet.ncols)
print(sheet.cell_value(4, 4))
for nx in range(sheet.nrows):
    print(sheet.row(nx))

from openpyxl import load_workbook

workbook = load_workbook("resources/file_example_XLSX_50.xlsx")

sheet = workbook.active

print(sheet.cell(2, 3).value)
```

## Scripts OPEN

```
with open("tmp/hello", 'w') as file:
    file.write("Linda!")

with open("tmp/hello_extend", 'a') as file:
    file.write("Sarah!")

with open("tmp/hello_once", 'x') as file:
    file.write("Hello stanger!")
```

## Path

```commandline
import os
import shutil

print(os.path.abspath(__file__))
PROJECT_ROOT_PATH = os.path.dirname(os.path.abspath(__file__))
print(PROJECT_ROOT_PATH)
print(os.path.join(os.path.dirname(os.path.abspath(__file__)), "tmp"))
# os.mkdir("")
# shutil.rmtree("tmp")  # rm -rf todo быть осторожными с этой командой
```

## PDF

```commandline
import os.path

import pypdf

reader = pypdf.PdfReader("resources/Python Testing with Pytest (Brian Okken) (1).pdf")

print(reader.pages)
print(reader.pages[1].extract_text())
print(os.path.getsize("resources/Python Testing with Pytest (Brian Okken) (1).pdf"))
```
## ZIP

```commandline
from zipfile import ZipFile

with ZipFile("Архив.zip") as reader:
    print(reader.namelist())
    text = reader.read("hello_extend").decode()
    print(text)
    reader.extract("new_image.svg", "resources")
```
