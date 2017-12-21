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


I'm not going on the details because they're not needed right know but it works basically as follows:

* Define a data structure to draw squares with varying colors. When you click one of them it send it's color to the outlet.
* [loadbang] triggers the scalars creation. [easyflow/hueSaturationLuminosity] is used to find their color.
* Left to right we have luminosity, from maximum to minimum.
* Down to up we have saturation, from maximum to minimum.
* Hue is controlled by an slider.

Here we face an issue. 

A lot of those objects are very complex. Every time you load an patch or an abstraction it has to parse the .pd file and load and connect everything. When PD finds an abstractions inside an abstraction then it does the same parsing over the corresponding .pd file. In our case only the abstractions responsible to calculating the colors are somewhat big. Now put a lot of this stuff together with lots of abstractions inside of abstractions and it can take you about 5~15 seconds to simply load an abstraction depending on your computer's speed. How can we minimize that?

At first i've created an abstraction that, given an index (there are 16x16=256 squares, so indexes range from 1 to 256) it would tell the color for the square on that index. There were two of that abstraction. One inside the initialization routine, to get the colors when creating the squares, and the other was on the routine that updates the colors when the slider is changed. While having this abstraction on every place you need it might seem more natural (like calling a function on an textual language) in Pure Data it actually loads everything each time the abstraction is used. How can we load it only a single time?

First things first: i've put it on a subpatch because it doesn't make sense now to have it on an abstraction. What i'm doing now is to send two values to this subpatch.

1. the index to be processed
2. a symbol containing where te result should be sent!

here is the main patch

![[guilla/colorPicker]](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/ColorPicker.png)

The routine that initialize the scalars is on the right. The [pd initialize] simply clears the data storing subpatch then send a [traverse( message to [pointer]. The rest, as you can see on the main patch:

1. Gets an index (with [easyflow/for])
2. send that index to **$0-rgbMaker** along with the symbol _$0-rgbCreate_
3. use the index to calculate the x and y positions of that scalar

Now let's see what happens inside [pd rgbMaker]

![colorPickerRgbMaker.png](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/colorPickerRgbMaker.png)

First the [send] object is set to target _$0-rgbCreate_ (in green on the main patch). Then the index is sent to get the right color for that scalar and finally this color is sent to _$0-rgbCreate_.

So actually our initializing logic would be

1. Gets an index (with [easyflow/for])
2. send that index to **$0-rgbMaker** along with the symbol _$0-rgbCreate_
   * a) set the [send] object to deliver the color to _$0-rgbCreate_
   * b) calculate and deliver the color
3. use the index to calculate the x and y positions of that scalar

This is our initializing logic. But the subpatch that updates the colors when the _hue_ slider is changed also needs to use [pd rgbMaker]. Here is [pd update]

![colorPickerUpdate.png](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/colorPickerUpdate.png)

What it does? Iterates through the scalars. For each, find it's index and send the index packed with _$0-rgbUpdater_ to [pd rgbMaker]. Which in turn sends the result to back to _$0-rgbUpdater_ and the code goes to the next scalar.