##  Password security issues 
* Password for Oracle connection is always stored encrypted in memory at server side during your browser session
* if "save login" is checked in login dialog, then connection info with encrypted password is stored as cookie in your local browser
* the key used for password encryption can be modified by setting environment variable SECRET_KEY_BASE to your private string value before running "java -jar Panorama.war"
* Even if stored passwords are encrypted, typed passwords in login dialog are transferred first time unencrypted from browser to server if you are using unencrypted http-connection
* Therefore it es suggested to run Panorama in https-mode for production purposes