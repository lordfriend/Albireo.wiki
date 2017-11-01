For the developer who want develop a web hook of this project.
# Overview

Web hook allows you to build an tool which can subscribe the event of Albireo server. Once an event is triggered. Albireo server will send an HTTP POST event to your registered URL. Web hook can useful to make some
notification when an episode is downloaded and push the notification to user.

## Events
There several events available. See Web Hook Events

## How it works

A Web hook relies on several APIs and responds several events to work. To make thing simple, we explain the interaction of web hook and Albireo server by different scenarios. 

### Initial Scenarios.

When you setup an web hook, it is waiting for events. At this very point of time, Albireo server doesn't know the web hook and the web hook is either not allow to access any API. You need register the web hook (if you are not admin, contact admin to help you register your web hook). 

When a web hook is registered, a keep alive event will be emitted to your configured URL, Web Hook should consume this event and save the web_hook_id to a persistent storage. and then respond this id as http response body.

After known the id of web hook, it should actively request the revive API to finish this procedure.

The whole scenario time sequence chart:

![Initial Scenario](https://github.com/lordfriend/Albireo/blob/gh-pages/initial-scenario-webhook.png)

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

