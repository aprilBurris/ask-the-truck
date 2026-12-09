# ask-the-truck

## How it works
1. When someone types a question on my truck page and click ask-btn, JavaScript uses fetch to send the POSt request to Render server (/chat).
2. Render is the middleman (a proxy) that receives the POST/chat from truck page.
3. The backend code reads the secret key on Render, attaches it to the request and sends it to Google Gemini API server.
4. Gemini processes the prompt and send the full response back to the render server.
5. Render sends the plain text back to the food truck page.
6. JavaScript grabs that text and updates the HTML on the screen to be read.

## Where the key is
The key is inside the Render dashboard settings rather than in my code files. Render injects the real value into my app's memory only when the server is awake.
It never gets saved to GitHub, live page, VS code, and NOT in the DevTools.
I checked: searching this repo for "AIza" finds nothing.

## Links
- Live site: https://aprilburris.github.io/ask-the-truck/
- proxy-key: https://proxy-key-fkiz.onrender.com/