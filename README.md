# Ganeshaa Sutra website

A responsive one-page static website built with HTML, CSS and vanilla JavaScript.

## Deploy to Netlify
1. Create a new GitHub repository (for example `ganeshaa-sutra-website`).
2. Upload `index.html` to the repository root.
3. In Netlify, choose **Add new site → Import an existing project**.
4. Connect the GitHub repository.
5. Leave the build command empty and set the publish directory to `.`.
6. Deploy. Netlify will provide a `*.netlify.app` URL.

## Before publishing
- The official Ganeshaa Sutra logo is included as `ganeshaa-sutra-logo.png`.
- Add the business phone number / WhatsApp link and email address.
- Confirm product categories and descriptions are accurate.
- The page intentionally contains no prices.
- Product visuals are CSS illustrations; no external product-photo dependency is used.


## Contact form email notifications
The contact form uses Netlify Forms (`gs-enquiry`). After deploying:
1. Open the site in the Netlify dashboard.
2. Go to **Forms** and confirm `gs-enquiry` is detected (submit one test enquiry if needed).
3. Open **Project configuration / Site configuration → Notifications → Form submission notifications**.
4. Add an email notification and set the recipient to `ganeshaasutra@proton.me`.
5. Submit a test enquiry from the live website and confirm it arrives.

Netlify must have form detection enabled for the site. The static form cannot send email by itself; Netlify Forms handles submissions and the notification setting routes them to the inbox.
