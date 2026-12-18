I created the site as a single index.html file, and you can see how it looks here: https://claude.ai/artifact/SakthK3dtmCMxsUeCtN7m3

It follows your screenshot: header with phone numbers and nav, orange and black hero, the trust badges row, and the 8-card services grid. I also added Projects, For Contractors, About, and Contact sections so the nav links work.

Two differences from your screenshot

Photos: I can't pull in real photos, so the hero and service cards use colored gradients and panel patterns. To add real ones, put your images in an images/ folder and set background-image: url(images/yourphoto.jpg) on the matching .c1 to .c8 rules in the CSS (or on .hero).
Logo: I drew a simple sun-and-text logo with CSS. You can swap it for your real logo file.

The code
The full file is at /mnt/user-data/outputs/index.html, so download it from there. It has no dependencies.

Run and edit it in VS Code

Install VS Code, then open the folder containing index.html (File → Open Folder).
Install the Live Server extension (by Ritwick Dey).
Right-click index.html and choose Open with Live Server. The site opens in your browser and refreshes every time you save.
Or just double-click index.html to open it in a browser.

Host it on GitHub

Create a new repository and upload index.html (and your images/ folder if you add one).
Go to Settings → Pages, set the source to your main branch (root folder), and save.
Your site will be live at https://yourusername.github.io/repo-name/ within a minute or two.

Contact form
The form sends to nwmaster6@gmail.com through the free FormSubmit service, and you don't need a server for it. To change the destination later, edit the email in the <form action="https://formsubmit.co/..."> line.

The form only works once the site is hosted, so test it after putting it on GitHub Pages. It won't send from the preview link above.
The first time anyone submits it, FormSubmit emails that address a confirmation link. Click it once to activate the form, and after that submissions arrive normally.
Check your spam folder if you don't see the confirmation.

Once you have the real company email, update the form address. The page text uses operations@ctgreenestates.net as displayed contact info, so change that too if needed.