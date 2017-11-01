For the developer who want develop a web hook of this project.

# Create a web hook

## Setup an http/https server.

You should create an application which start an http/https server with a domain or fixed IP address. 
After you've done develop. make it online and move to the next step

## Register web hook

To register your web hook, you can contact the admin. If yourself is an admin, go to the admin panel.
fill the new web hook dialog with the three key information about your web hook.

- name, this is the name of your web hook, it must be unique among the Albireo server.
- description, it is also required to tell the user what is the web hook supposed to do and what's the privacy policy. Note that this is only a plain text. html or markdown is not worked.
- url, this is your web hook access point, the Albireo server will send event to this url. it must respond correctly.

## Tell your user to add a token for your web hook.

