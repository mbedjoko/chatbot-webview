# chatbot-webview

A minimal, full-screen web page that embeds an AI chatbot built with [Chatbase](https://www.chatbase.co/). It's meant to be loaded inside a mobile app's **WebView** (Android `WebView`, iOS `WKWebView`) or opened directly in a browser.

## How it works

`index.html` contains a single borderless `<iframe>` that fills the whole viewport and points to the Chatbase chatbot. Page margins and scrolling are disabled so the chat feels native inside an app. Microphone and clipboard permissions are allowed for voice input and copying replies.

## Usage

**In a browser:** open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

**In an Android app:**

```java
WebView webView = findViewById(R.id.webview);
webView.getSettings().setJavaScriptEnabled(true);
webView.getSettings().setDomStorageEnabled(true);
webView.loadUrl("https://<your-host>/index.html");
```

**Use your own bot:** replace the chatbot ID in the iframe `src` with the one from your Chatbase dashboard (**Connect → Embed**).

## Deploy

The page is static, so any static host works (GitHub Pages, Netlify, Vercel).
