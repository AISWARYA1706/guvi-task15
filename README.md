login_pgde.py

import time
import pytest
from pages.population_page import PopulationPage

def test_live_population(setup):
    population_page = PopulationPage(setup)

    print("\n Live World Population Count (Press CTRL+C to stop)\n")
    try:
        while True:
            population = population_page.get_population_count()
            print("Current Population:", population)
            time.sleep(2)  # Update every 2 seconds
    except KeyboardInterrupt:
        print("\n Stopped by user.")

        test_login_ddt.py

        import pytest
from selenium import webdriver
from pages.login_page import LoginPage
from openpyxl import load_workbook
from datetime import datetime

excel = load_workbook("input.xlsx")
sheet = excel["LoginData"]

# Load data from Excel
data = []
for r in range(2, sheet.max_row + 1):
    test_id = sheet.cell(r, 1).value
    username = sheet.cell(r, 2).value
    password = sheet.cell(r, 3).value
    tester = sheet.cell(r, 6).value
    data.append((r, test_id, username, password, tester))

@pytest.mark.parametrize("row, test_id, username, password, tester", data)
def test_login_ddt(row, test_id, username, password, tester):

    driver = webdriver.Chrome()
    driver.maximize_window()
    driver.get("https://opensource-demo.orangehrmlive.com/web/index.php/auth/login")

    login = LoginPage(driver)

    login.enter_username(username)
    login.enter_password(password)
    login.click_login()

    # Evaluate login result
    if login.is_login_successful():
        result = "PASS"
    else:
        result = "FAIL"

    # Write Output to Excel
    sheet.cell(row, 4).value = datetime.now().strftime("%Y-%m-%d")
    sheet.cell(row, 5).value = datetime.now().strftime("%H:%M:%S")
    sheet.cell(row, 7).value = result

    excel.save("input.xlsx")
    driver.quit()
