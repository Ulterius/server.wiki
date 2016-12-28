The screen share protocol in Ulterius works by looking for difference in individual frames of the desktop. These changes are then sent to the client as patches which can be stitched into the canvas. 

Screen capture data is packed into the following binary format

```
-----Body-----
Guid (byte[])
Bounds X (int)
Bounds Y (int)
Bounds Top (int)
Bounds Bottom (int)
Bounds Left (int)
Bounds Right (int)
Jpeg Patch (byte[])
----------
```
When starting an Ulterius screen share stream these patches will be sent to you in real time. 
