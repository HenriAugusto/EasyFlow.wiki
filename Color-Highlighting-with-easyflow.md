This article is about a resource i've been using in my Pure Data programming throughout the years. It is simply my suggestion, based on my practical experience, of you you **can** do to better organize your code in case you need it. There are **no rules** and **no right or wrong** here.

I've devised those practices naturally to solve some organization challenges when writing complex code. From time to time i question, change or expand those contexts. I've decided to share them in hope they might me useful for other people. I'm, of course, open to suggestions and hear about your experience.

PD is graphical language. So managing space is crucial to organizing your code (especially if you're using small displays).

You should see examples of color highlighting throughout the library.

*(if you don't know what an abstraction does just check easyflow-help.pd. Every examples use only vanilla and easyflow unless otherwise noted)*

***

First i'm going to show you why using color highlighting might be useful and show some examples. Then finally i'm going to show how to do it using easyflow.

Let's take a look at [easyflow/listConcatenate].

First of all, wireless connections ([send][receive]) are not only useful to send messages to other canvases but they're also very useful to avoid crossing your "cables" around the screen! 

This is [easyflow/ListConcatenate] without any wireless connections! Ew!
![[easyflow/ListConcatenate] abstraction without colors and wireless connections](https://github.com/HenriAugusto/EasyFlow/blob/master/wikiFiles/ListConcatenateNoWireless.png)

Now let's get rid of this mess using wireless connections

![[easyflow/ListConcatenate] abstraction without colors but with wireless connections](https://github.com/HenriAugusto/EasyFlow/blob/master/wikiFiles/ListConcatenateWithWireless.png)

Image you don't know (maybe you really don't) what this code does. How fast can you figure it out? How easy it is to follow the data flow? How many wireless connections are there? Now let's do something to make it easier for our eyes to find matching [send][receive] objects. For each unique [s][r] name we will add a colored [cnv] object besides it, with a matching unique color. (unique name = unique color)

![[easyflow/ListConcatenate] abstraction with colors!](https://github.com/HenriAugusto/EasyFlow/blob/master/wikiFiles/ListConcatenateColorHighlight.png)

A breeze, right? You can almost instantly find matching [s][r] objects on the same page. You can rapidly count there are 4 unique [s][r] names. 

Now, what about the [r $0-outlet]? Where is it's matching [s] objects? They're not on this page, but you can easily find it by following the circles besides sub patches to find it. Noticed an black circle besides _testForOneElementLists_? Just open it and here it is!

![[easyflow/listConcatenate] subpatch!](https://github.com/HenriAugusto/EasyFlow/blob/master/wikiFiles/ListConcatenateColorHighlightSubpatch.png)

For an example that uses this highlighting more extensively let's take a look at [easyflow/for]

![[easyflow/for]](https://github.com/HenriAugusto/EasyFlow/blob/master/wikiFiles/forColorCircDemo.png)

Let's say you want to find the matching [send]s for the [r $0-direction]. From the top level patch you already know that all of them are inside [pd modeCheck].
Then you open it and you see there is one inside [pd mode1] and other inside [pd mode2]. 
After looking at [pd mode2] You've just found the one inside it.
After looking at [pd mode1] is still you can quiclky find it is inside [pd checkDirection].

Easy, right? No need to hit ctrl+f and have a thousand windows opening and clustering your view. This is specially true if you have many sends/receives with similar names, for example [$0-initialize] or anything you might use a lot. Using the "find tool" is not reading your code. Browsing your patch **is** reading your code.

Say, if you're looking for a specific send/receive name related to some functionality of your code, like for example reading a sample from the disk, you will directly "follow the circles" from the top level down to your object starting by clicking on your subpatch that is responsible by reading a sample from the disk. Instead of searching the [s][r] objects in creating order ("ctrl+f") method you will only see the windows related to what you're looking for, because you know your code and you've marked it.

***

I also like to mark [inlet]s and [outlet]s. This gives mainly two advantages:

* You can easily find and distinguish them.
* It becomes evident when you accidentally change their order!

The second advantage is important because when you create an abstraction the inlets and outlets are shown in the parent patch according to their position!

![easyflowMapImg.png](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/easyflowMapImg.png)

I mark them with an rectangle containing it's number with a black background and white label.

***

Only by using those rectangles and circles you can do wonders to organize your code. There is one more kind of wireless connection that i like to mark. Let's call it "variable wireless connection". Below is an simple example of how to do it

![variableWirelessConnection.png](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/variableWirelessConnection.png)

For this one i will use an example from the [Guilla](https://github.com/HenriAugusto/Guilla) library. It is a in-patch color picker.

![color picker demo.gif](https://github.com/HenriAugusto/Guilla/blob/master/images/colorPickerDemo.gif)

I'm not going on the details because it is not needed but it works basically by defining using data structures to define and draw squares with varying colors. When you click one of them it send it's color to the outlet.

Here we face an issue. 

A lot of those objects are very complex. Everytime you load a patch it has to parse the .pd file and load and connect everything. The abstractions responsible to calculating the colors are themselves somewhat big. Now put a lot of this stuff together and it can take you about 5 seconds to simply load an abstraction. How can we minimize that?