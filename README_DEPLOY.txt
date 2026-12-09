SMART RIDE CHENNAI — PWA DEPLOYMENT BUNDLE
==========================================

Folder Structure to Upload to GitHub (for Vercel or Cloudflare Pages):
1. index.html       -> Rename your downloaded 'smart_ride_chennai.html' to 'index.html'
2. manifest.json    -> Included in this ZIP
3. sw.js            -> Included in this ZIP
4. icon-192.svg     -> Included in this ZIP
5. icon-512.svg     -> Included in this ZIP

How to Enable One-Tap App Install inside index.html:
Paste these two snippets inside your index.html file:

1) Inside <head> ... </head>:
<link rel="manifest" href="/manifest.json">
<meta name="theme-color" content="#06b6d4">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

2) Just before </body>:
<script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker.register('/sw.js').catch(() => {});
    });
  }
</script>
