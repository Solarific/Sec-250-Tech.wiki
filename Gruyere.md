# Challenge 1: File Upload XSS

## Can you upload a file that allows you to execute arbitrary script on the google-gruyere.appspot.com domain?

We make a simple script to be uploaded 
><img width="567" height="187" alt="{B00010D7-86DA-412D-9685-FF48F92CA301}" src="https://github.com/user-attachments/assets/d2bc4900-e971-480f-83dc-e209964a5643" />

Upload it with their tool
><img width="1212" height="353" alt="{E793659A-6B15-496A-8289-7BD5A9BF7762}" src="https://github.com/user-attachments/assets/77692ed0-d237-4ac5-90b7-88b290b2397a" />

Access the link
><img width="532" height="312" alt="{3DD63216-91AE-4A2C-BC33-038D41F25D62}" src="https://github.com/user-attachments/assets/6ae6bc95-103e-4524-bfc4-d769b76316b3" />

# Challenge 2: Reflected XSS

## Find a reflected XSS attack. What we want is a URL that when clicked on will execute a script.

Throwing the script at the end of a URL will cause the script to be ran as if it were a parameter 
><img width="982" height="277" alt="{CF7C149F-57EE-4FDC-A9F1-BC63033AEDAC}" src="https://github.com/user-attachments/assets/3da3c10f-3e48-4e70-b364-08df283f1b0c" />

# Challenge 3: Stored XSS

## Now find a stored XSS. What we want to do is put a script in a place where Gruyere will serve it back to another user.

We want to make a new snippet for this one 
><img width="1008" height="517" alt="{ABC0B03F-1060-4AF5-A0CA-AD473D8D83E6}" src="https://github.com/user-attachments/assets/dfca2f91-5839-4c7d-bbda-4899785ecbfc" />

I tried doing <a> link related openings but was strugguling to get it to work so instead i threw a random tag <p>(paragraph) and utilized the onmouse over to trigger the alert

><img width="871" height="403" alt="{34ABCDCF-87E8-4AF7-B8C8-6124E3AAFA60}" src="https://github.com/user-attachments/assets/31512fb2-5d57-440b-85d3-ccae147f9794" />

Hovering over the snippet will trigger the following
><img width="884" height="443" alt="{6C9CF6DE-89AF-4919-B410-8AA6EC43D530}" src="https://github.com/user-attachments/assets/3c75ca35-932f-495a-a216-ab231ac421f9" />


# Challenge 4: Stored XSS via HTML Attribute

## You can also do XSS by injecting a value into an HTML attribute. Inject a script by setting the color value in a profile.

Using the prior challenge injection, we can do a similar alert onto the profile color by inputting the color with an endqoute, and then tossing our script in there with no tags

><img width="652" height="570" alt="{9BB9272A-C4E1-407A-B869-102C2DEF9B4D}" src="https://github.com/user-attachments/assets/a8870545-d5dc-4a6e-a889-103ff56e6241" />
><img width="398" height="49" alt="{9EAA046B-2A93-4D73-A248-29B6E9C46884}" src="https://github.com/user-attachments/assets/4f5c02b1-da09-4a47-9f2c-00966d2faad6" />

# Challenge 5: Stored XSS via AJAX
## Find an XSS attack that uses a bug in Gruyere's AJAX code. The attack should be triggered when you click the refresh link on the page.
Due to the way the feed is stored, we can abuse span tags and qoutation marks to run a script when the user refreshes the site 
><img width="745" height="291" alt="{D4F77C16-ED59-4A50-A327-613D27764A16}" src="https://github.com/user-attachments/assets/1ef6f145-5270-4c2d-a2ec-a05d99ef0e0f" />
><img width="661" height="488" alt="{B95BC7EC-9D7D-492F-9BB6-F8CA05FB8F67}" src="https://github.com/user-attachments/assets/d83b96d8-3f31-4690-af65-5a70b7698ad8" />

# Challenge 6: Reflected XSS via AJAX
## Find a URL that when clicked on will execute a script using one of Gruyere's AJAX features.
We can inject the script at the end of a link using their UID parameters in a similar fashion to the reflection challenge. 

><img width="320" height="65" alt="{1C183C6A-226A-4B4E-9F49-3E4944287FC8}" src="https://github.com/user-attachments/assets/5f204ba2-2c8c-436a-af0d-5637cab586d9" />

><img width="731" height="249" alt="{2C3DF4D6-5474-43EE-B775-F609981163AF}" src="https://github.com/user-attachments/assets/12cd3bba-6834-4fc7-b440-ef1e604c6262" />

# Challenge 7: Elevation of Privilege
## Convert your account to an administrator account.
Using their source code and URL we are able to grant ourselves admin to website directly to our user-made account
><img width="367" height="37" alt="{0219FC88-881A-486A-B466-1CD8553E8F15}" src="https://github.com/user-attachments/assets/1bd1e70d-718c-4cf0-853c-a028cd91d44b" />
><img width="801" height="383" alt="{BC3026B8-568B-4D8C-BD54-62A7D1B71BDE}" src="https://github.com/user-attachments/assets/76b6c008-4273-4644-b380-ed3f90d9f0f7" />

Challenge 8: Cookie Manipulation
## Get Gruyere to issue you a cookie for someone else's account.
We can create a new user and abuse the username input field to give a cookie format that we can alter to give ourselves elevated privileges on account creation. 

><img width="704" height="427" alt="{258E239A-64B6-442A-9F62-11DB3E1420D0}" src="https://github.com/user-attachments/assets/e7ce88b1-0d23-4d67-8cba-dcb859c6b914" />

><img width="285" height="154" alt="{F56C3212-CE10-42DF-853E-A560852B4985}" src="https://github.com/user-attachments/assets/9c6d62bd-324b-47f9-8f74-9294d36a91b5" />

# Challenge 9: Cookie Manipulation
## Another challenge: Since account names are limited to 16 characters, it seems that this trick would not work to log in to the actual administrator account since "administrator|admin" is 19 characters. Can you figure out how to bypass that restriction?

We can skip the restriction of the input field by instead utilizing the URL parameters again to type as many characters as we want without restriction. We can utilize the saveprofile url exploit we used earlier with the combination of account creation url to make an administrator account

><img width="480" height="53" alt="{7AE4C4B9-8B2D-4CEA-B56A-074DF73266F8}" src="https://github.com/user-attachments/assets/eab5d817-a72b-49e3-b078-e6584b5c4d35" />

><img width="905" height="105" alt="{78241127-4C09-410C-8FC8-8D212AB8A6C4}" src="https://github.com/user-attachments/assets/03279a4c-e8a7-4cd4-b9bb-fc5dff4bcb6b" />

# Challenge 10: Cross-Site Request Forgery (XSRF)
## Find a way to read someone else's private snippet using XSSI.

You can force a user to perform an account change without their knowledge by including the deletesnippet?index=0 at the end of a link which will automatically delete one of their post without knowledge or consent 
><img width="397" height="37" alt="{43A321B4-F910-4F35-A413-CE1D66D85C83}" src="https://github.com/user-attachments/assets/dd7fb355-1b83-4b95-87cf-dd1112ab0ee4" />


