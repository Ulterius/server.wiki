The Ulterius id is set on your browser when you first connect to the Ulterius server, this id can be viewed by inspecting the coookies on your websocket connection.

![](https://i.imgur.com/98pSd16.png)

If you are writing a non web browser implementation of the Ulterius client, be sure your websocket library supports cookies. It does not have to be persistent, however, there is some security built into using a persistent cookie. 

Only a single valid session can exist for an Ulterius id. If you log into Ulterius in one tab and attempt to login in another tab, the Ulterius server will reject the connection and send an alert to the original session. 


Ulterius ids are persistent in a single browser, but not across browsers. Incognito browsers will generate a new id. 

