# Welcome to the Email-scarper wiki!

This Python code is a basic web scraping script designed to scrape email addresses from web pages within a specified domain. It uses the BeautifulSoup library for parsing HTML and the requests library for making HTTP requests to web pages. The script follows a breadth-first search (BFS) approach to explore web pages within the domain and extract email addresses. Below is a breakdown of the code and how to use it:

## How to Use:
Ensure you have Python installed on your system, along with the required libraries (requests, BeautifulSoup, lxml).

Copy the code into a Python file (e.g., email_scraper.py).

Run the script in your terminal or command prompt.

When prompted, enter the target URL (e.g., "https://example.com/") you want to start the scanning process from.

The script will begin scanning web pages within the domain and extract email addresses. It will stop after processing 100 URLs or when interrupted with Ctrl+C.

Once the scanning is complete, the script will print the extracted email addresses on the screen.