# ask-the-truck

## How it works
1. When a user click ask-btn, my `script.js` triggers the `askTruck` function.
2. `script.js` sends a *fetch* with the question to the **proxy-key** server on Render.
3. **Proxy-Key** add my Gemini Key and ask Gemini.
4. **Gemini** receives the authenticated request and processes it.
5. It returns the raw response **(JASON)** back to the proxy-key on Render.
6. It then sends it back (clean and formatted) as the response to the *fetch* call.
7. The answer is then displayed in the answer.

## Where the key is
The key is store in my Proxy-Key on Render. It never gets saved to GitHub, live page, VS code, and NOT in the DevTools.

## Links
- Live site: https://aprilburris.github.io/ask-the-truck/
- proxy-key: https://proxy-key-fkiz.onrender.com/