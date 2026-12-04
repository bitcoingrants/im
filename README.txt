CREW STUDIO — EDITABLE DEMO WEBSITE

OPEN THE PROJECT
1. Extract this ZIP file.
2. Open the inner crew_demo_website folder in VS Code.
3. Open index.html in a browser (or use Live Server).
4. Edit index.html and press Ctrl+S to save.

CHANGE THE DEMO USERNAME AND PASSWORD
1. Open index.html.
2. Find: MAIN WEBSITE SETTINGS — EDIT THIS SECTION.
3. Find SITE.login.
4. Change these two values:
   username: "your-new-username",
   password: "your-new-password",
5. Save index.html and refresh the browser.

SHOW OR HIDE THE CREDENTIAL HINT
Inside SITE.login, set showCredentialHint to true or false. This controls
the demo username/password hint displayed below the login form.

CHANGE THE PICTURE AT THE TOP-RIGHT OF THE NOTICE PAGE
1. Put your JPG, JPEG, PNG, or WebP picture inside the assets folder.
2. In index.html, find SITE.notice.picture.
3. Set it to the exact relative path, for example:
   picture: "assets/my-picture.jpg",
4. The spelling and file extension must match the actual filename exactly.
5. Save and refresh the browser.

The included example is assets/notice-photo.jpeg. You can replace that file
with your own photo using the same filename, or keep your photo under a new
filename and update SITE.notice.picture. Do not put the photo beside the ZIP;
put it inside the extracted crew_demo_website/assets folder.

OTHER EDITABLE CONTENT
The SITE settings in index.html control the brand, navigation, colours,
homepage hero, collection, product cards and images, footer, login labels,
notice picture and text, all five notice paragraphs, loading delays,
Accept/Decline labels, and result messages. Product cards can be added or
removed by editing the SITE.products array.

LOADING TIMES
SITE.behaviour.loginDelayMs is 4000 (4 seconds).
SITE.behaviour.decisionDelayMs is 3000 (3 seconds). Values are milliseconds.

IMPORTANT
This is a front-end demonstration. Demo credentials are visible in the source
code and are not secure authentication. Do not use real passwords or real
account credentials. The page does not create a real contract or legal agreement.


MODEL PHOTO ASSETS
------------------
The main page now has eight model photos stored in the assets folder.
To change a model photo:
1. Add your JPG, JPEG, PNG or WEBP file to the assets folder.
2. Open index.html in Visual Studio Code.
3. Find SITE -> products near the top of the script.
4. Change the image path, for example: image: "assets/my-model.jpg".

The first gallery photo is a tasteful swimwear fashion editorial. The eighth
is a shirtless adult male fashion editorial portrait.

LOGIN HINT
----------
The username/password hint below the login form has been removed from the page.
Your editable demo login values remain in SITE.login.username and
SITE.login.password in index.html.

AFTER-LOGIN PHOTO
-----------------
The picture at the top-right of the notice page is retained and remains editable
at SITE.notice.picture. Its current path is assets/notice-photo.jpeg.
