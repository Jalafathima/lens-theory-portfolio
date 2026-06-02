# Lens Theory Photography Deployment

This is a static website, so it can be deployed free on GitHub Pages, Netlify, or Vercel.

## GitHub Pages

1. Create a GitHub repository and push this folder.
2. Open the repository on GitHub.
3. Go to Settings > Pages.
4. Choose Deploy from a branch.
5. Select the `main` branch and `/root`.
6. Save. Your site URL will look like:

```text
https://your-username.github.io/repository-name/
```

## Netlify

1. Go to Netlify and choose Add new site.
2. Import your GitHub repository.
3. Leave build command empty.
4. Set publish directory to:

```text
.
```

5. Deploy. Netlify will give you a free public URL.

## Vercel

1. Go to Vercel and choose Add New Project.
2. Import your GitHub repository.
3. Keep framework preset as Other.
4. Leave build settings empty.
5. Deploy. Vercel will give you a free public URL.

## Create Website QR Code

After deployment, replace `YOUR_WEBSITE_URL` below with your real website URL:

```text
https://api.qrserver.com/v1/create-qr-code/?size=1000x1000&data=YOUR_WEBSITE_URL
```

Open that link in your browser, download the QR image, and place it in:

```text
qr/website-qr.png
```

Use the QR code on visiting cards, brochures, posters, reels, and social media posts so clients can instantly open the Lens Theory portfolio.
