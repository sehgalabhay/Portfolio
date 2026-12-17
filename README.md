# Abhay Sehgal – portfolio website

A static website: plain HTML, CSS and JavaScript with no build step and nothing to install.

## View it on your own computer

Double-click `index.html`. It opens in your browser and works offline (only the web fonts need internet; without it the page falls back to system fonts).

To run it as a small local web server instead:

```
cd portfolio
python -m http.server 8000
```

Then open http://localhost:8000

## Put it online for free

- **GitHub Pages:** create a repository named `<your-username>.github.io`, upload everything in this folder, and the site appears at `https://<your-username>.github.io`.
- **Netlify:** go to app.netlify.com/drop and drag this whole folder onto the page.
- **Any web host:** upload the folder contents to the public web root (often `public_html`).

Keep `index.html` and the `assets` folder side by side.

## What's inside

```
index.html                      the whole site
assets/abhay.jpg                profile photo (from the CV)
assets/docs/Abhay_Sehgal_CV.pdf the CV behind the "Download CV" buttons
assets/certs/                   certificate and letter images (full size + "-thumb")
assets/dash/                    dashboard screenshots
```

## Editing

- **Text** (about, experience, education, skills): edit it directly in `index.html`.
- **Certificates and dashboards:** near the bottom of `index.html` there are two lists, `DASHBOARDS` and `CREDENTIALS`. To add a certificate, put `my-cert.jpg` and `my-cert-thumb.jpg` (about 640 px wide) in `assets/certs/`, then add a line such as:

  ```js
  { id:"my-cert", cat:"data", title:"Course name", issuer:"Provider", date:"Jan 2027", verify:"https://..." },
  ```

  `cat` is one of `data`, `finance`, `eng` or `work`; `verify` is optional.
- **New CV:** replace `assets/docs/Abhay_Sehgal_CV.pdf` and keep the same file name.

Phone number and street address are intentionally left off the public page; the email and LinkedIn buttons handle contact.
