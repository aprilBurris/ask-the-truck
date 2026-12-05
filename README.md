# ask-the-truck

## How it works
1. My food truck page sends my question to proxy-key on Render (POST /chat).
2. My proxy-key adds my secret key and asks Gemini.
3. My proxy-key sends back only the answer. My page shows it.

## Where the key is
The key is a Render environment variable (GEMINI_API_KEY).
It is NOT in this repo on GitHub, NOT in my Live page, Not on my VS code, and NOT in the browser.
I checked: searching this repo for "AIza" finds nothing.

## Links
- Live site: https://aprilburris.github.io/ask-the-truck/
- proxy-key: https://proxy-key-fkiz.onrender.com/