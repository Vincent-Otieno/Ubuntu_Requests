# Ubuntu Requests  

A mindful image-fetching tool built with Python and the `requests` library.  
It follows Ubuntu principles of **community, respect, sharing, and practicality** while connecting to the wider web.  

---

##  Features  
- Fetch images from the web using a given URL (or multiple URLs).  
- Automatically creates a `Fetched_Images` folder if it doesn’t exist.  
- Extracts filenames from URLs or generates unique ones if missing.  
- Prevents duplicate downloads by checking for existing files.  
- Verifies that the response is an image before saving (`Content-Type` check).  
- Gracefully handles errors such as timeouts, invalid URLs, or connection issues.  

---

##  How to Run  

### Prerequisites  
- Python 3.8+  
- `requests` library  

Install requirements:  
```bash
pip install requests

## 𝐑𝐮𝐧𝐧𝐢𝐧𝐠 𝐭𝐡𝐞 𝐒𝐜𝐫𝐢𝐩𝐭
python fetch_image.py

## 𝐄𝐱𝐚𝐦𝐩𝐥𝐞 𝐎𝐮𝐭𝐩𝐮𝐭
Welcome to the Ubuntu Image Fetcher
A tool for mindfully collecting images from the web

Please enter the image URL(s) (separate multiple with commas): https://example.com/ubuntu-wallpaper.jpg
Successfully fetched: ubuntu-wallpaper.jpg
Image saved to Fetched_Images/ubuntu-wallpaper.jpg

Connection strengthened. Community enriched.

