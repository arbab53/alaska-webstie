# alaska-batteries-website

Alaska Batteries website source (static HTML/CSS/JS) with a small amount of PHP (`config.php`, `send-email.php`) for server-side behavior.

## Local preview

From the repository root:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

You can also use any static server.

> Note: PHP files require a PHP-capable host and do not run on GitHub Pages.

## Hosting note

If you need `config.php`/`send-email.php` to run, prefer a PHP-capable host (for example Netlify with compatible functions setup, Vercel with server-side support, or a traditional PHP host).
