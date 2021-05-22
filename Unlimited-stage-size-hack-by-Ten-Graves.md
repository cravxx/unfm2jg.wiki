It seems that not many people really know how to do this hack, and there are plenty of arguments of what to change and what not to change. There are 3 main parts of hacking the stage limit, and these are listed below:

1) **Unlimited track pieces:**

This one is easy. You just need to change this in void run in GameSparker:

![](https://imgur.com/NFk1qmB.png)

The "1500" indicates the number of pieces the game can handle in a stage (the actual figure may not be 1500 for you; this is just an example), including walls and the actual cars. Simply increase this number so that more pieces can be used in a stage.

2) **Unlimited piece commands:**

By "piece commands" I mean the indexes of the track pieces in the stage code (like "p", "pt", "pr", etc.). There's actually a limit on how many piece commands you can have in a stage though. To increase this, go here in CheckPoints (this should be near the top):

![](https://imgur.com/RduMiXt.png)

Simply change the 140s to a higher value. 

In theory you do not need to do this part but I highly recommend that you do. Piece commands help guide the AI; without them they'll be all over the place.

3) **Unlimited "wall area":**

Did you know that the polygons you see on the ground of a stage disappear as you go out of the walls? They only appear within the walls of a stage, but if the walls occupy an area that is too big, the game will freeze at the stage select. This is because there is a limit on how many polygons there can be in a stage, so if the area is too big, then there'll be too many polygons. To change this, go to Medium and search for the following code:


```
public Medium()
```


Below this look for this code:

![](https://imgur.com/0F4QDy3.png)

Simply change the 9700s to a higher value; this allows more polygons to be loaded into a stage so you can have longer walls.

4) Go to **Trackers.class** and increase the size of the arrays (i.e. replace the 6700s with something bigger, like 670000).

5) Credits to **DragShot** for this part:

I want to contribute a little something to this hack guide.

Shax followed this tutorial, but then started getting issues with the stage select area, and sent me his sources in search of a helping hand.

The problem is in this area of **GameSparker.run()**:

![](http://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t34.0-12/11042246_826304034109116_776119794_n.jpg)

Simply increase the size of that array a bit (in this case, I did it from 200 to 250) to make the game able to render more pieces at once during the preview. Otherwise, you'll probably get an ArrayOutOfBoundsException while previewing stages too crowded.

Hope this comes in handy to someone.

(This part is optional and you may not have to do it, but I recommend you do it anyway since it at least lets you have crowded stages :P)

That's it. Enjoy your huge stages!