import requests
import os
from urllib.parse import urlparse

# Directory for saving fetched images
SAVE_DIR = "Fetched_Images"


def fetch_image(url):
    """
    Fetch an image from the given URL and save it locally.
    Returns the filepath if successful, otherwise None.
    """
    try:
        # Create directory if it doesn't exist
        os.makedirs(SAVE_DIR, exist_ok=True)

        # Fetch the image with a timeout
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Raises HTTPError for bad responses

        # Check headers to ensure it's an image
        content_type = response.headers.get("Content-Type", "")
        if not content_type.startswith("image/"):
            print(f"✗ Skipped (Not an image): {url}")
            return None

        # Extract filename from URL
        parsed_url = urlparse(url)
        filename = os.path.basename(parsed_url.path)

        # If URL has no filename, create one
        if not filename:
            filename = "downloaded_image.jpg"

        # Avoid duplicate downloads
        filepath = os.path.join(SAVE_DIR, filename)
        if os.path.exists(filepath):
            print(f"✗ Duplicate skipped: {filename}")
            return None

        # Save the image in binary mode
        with open(filepath, "wb") as f:
            f.write(response.content)

        print(f"✓ Successfully fetched: {filename}")
        print(f"✓ Image saved to {filepath}")
        return filepath

    except requests.exceptions.RequestException as e:
        print(f"✗ Connection error: {e}")
    except Exception as e:
        print(f"✗ An error occurred: {e}")
    return None


def main():
    print("Welcome to the Ubuntu Image Fetcher")
    print("A tool for mindfully collecting images from the web\n")

    # Allow multiple URLs separated by spaces
    urls = input("Please enter one or more image URLs (separated by spaces): ").split()

    for url in urls:
        fetch_image(url)

    print("\nConnection strengthened. Community enriched.")


if __name__ == "__main__":
    main()
