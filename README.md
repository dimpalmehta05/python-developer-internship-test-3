# python-developer-internship-test-3
Web Scraper for News Headlines. Objective: Scrape top headlines from a news website. Tools : Python, requests, BeautifulSoup Deliverables: Python script + .txt file of headlines
import requests
from bs4 import BeautifulSoup

def scrape_news_headlines(url, output_filename="headlines.txt"):
    """
    Scrapes news headlines from a given URL and saves them to a text file.

    Args:
        url (str): The URL of the news website to scrape.
        output_filename (str): The name of the text file to save the headlines.
    """
    try:
        # Send a GET request to the URL
        response = requests.get(url)
        response.raise_for_status()  # Raise an exception for bad status codes

        # Parse the HTML content using BeautifulSoup
        soup = BeautifulSoup(response.text, 'html.parser')

        # Find elements containing headlines (this will vary by website)
        # Example for a common news site structure: adjust selectors as needed
        headlines = []
        for h2_tag in soup.find_all('h2'):
            if h2_tag.a:  # Check if there's a link within the h2
                headlines.append(h2_tag.a.text.strip())
        
        # You might need to inspect the target website's HTML to find the correct selectors.
        # Common selectors for headlines include:
        # - h1, h2, h3 tags
        # - div or p tags with specific classes (e.g., <div class="headline-title">)
        # - a tags within specific parent elements

        # Save headlines to a text file
        with open(output_filename, 'w', encoding='utf-8') as f:
            for headline in headlines:
                f.write(headline + '\n')
        
        print(f"Successfully scraped headlines from {url} and saved to {output_filename}")

    except requests.exceptions.RequestException as e:
        print(f"Error fetching the URL: {e}")
    except Exception as e:
        print(f"An error occurred: {e}")

if __name__ == "__main__":
    # Replace with the actual URL of the news website you want to scrape
    news_website_url = "https://news.ycombinator.com/"  # Example URL
    scrape_news_headlines(news_website_url)
