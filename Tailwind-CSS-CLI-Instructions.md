# Tailwind CLI Guide

NOTE: _Node.js is required for this installation. To verify that Node.js is installed on your machine, you can run the command 'node -v'_

Npm (node package manager) dependencies can be viewed by running `npm install` in the command line

**Tailwind Install Steps:**

* Install Tailwind CSS via the npm command `npm install tailwindcss @tailwindcss/cli`

* This project also uses the tailwind/forms plugin so you will need to have it installed. The command `npm install -D @tailwindcss/forms` will install the plugin

* Create a .css file named 'tailwind.css' in the directory `lib/tailwindcss/`.

* In the `lib/tailwindcss/tailwind.css` file add the following imports `@import "tailwindcss"; @plugin "@tailwindcss/forms";`

*  Create another .css file named 'tailwind.css' but this time in the directory `wwwroot/css`. This will be the output file where the Tailwind CSS is generated and stored

* Run this command from the command line to generate the minified Tailwind CSS :

`npx @tailwindcss/cli -i ./src/UDS.Net.Forms/wwwroot/lib/tailwindcss/tailwind.css -o ./src/UDS.Net.Forms/wwwroot/css/tailwind.css --minify --watch`

* Finally in the `UDS.Net.Forms\Views\Shared\_LayoutHtmlHeadPartial.cshtml` add this tag:

`<link rel="stylesheet" href="~/_content/UDS.Net.Forms/css/tailwind.css" />`


Run the app and you should now see Tailwind CSS styling in effect! To generate additional Tailwind utility classes, you will need to run the npx command again.

