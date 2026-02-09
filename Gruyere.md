Challenge 1: File Upload XSS

Can you upload a file that allows you to execute arbitrary script on the google-gruyere.appspot.com domain?

We make a simple script to be uploaded 
<img width="567" height="187" alt="{B00010D7-86DA-412D-9685-FF48F92CA301}" src="https://github.com/user-attachments/assets/d2bc4900-e971-480f-83dc-e209964a5643" />

Upload it with their tool
<img width="1212" height="353" alt="{E793659A-6B15-496A-8289-7BD5A9BF7762}" src="https://github.com/user-attachments/assets/77692ed0-d237-4ac5-90b7-88b290b2397a" />

Access the link
<img width="532" height="312" alt="{3DD63216-91AE-4A2C-BC33-038D41F25D62}" src="https://github.com/user-attachments/assets/6ae6bc95-103e-4524-bfc4-d769b76316b3" />

Challenge 2: Reflected XSS

Find a reflected XSS attack. What we want is a URL that when clicked on will execute a script.

Throwing the script at the end of a URL will cause the script to be ran as if it were a parameter 
<img width="982" height="277" alt="{CF7C149F-57EE-4FDC-A9F1-BC63033AEDAC}" src="https://github.com/user-attachments/assets/3da3c10f-3e48-4e70-b364-08df283f1b0c" />

Challenge 3: Stored XSS

 Now find a stored XSS. What we want to do is put a script in a place where Gruyere will serve it back to another user.





