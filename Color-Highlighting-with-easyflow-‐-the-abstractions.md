I'm assuming you've read all the previous chapters about the concepts of color highlighting.

Now let's take a look at the objects created for the purpose of aiding you in making your code more readable.

### [colorCnv]

![[easyflow/colorcnv]](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/colorCnvDemo.png)

this object creates internally an rectangle [cnv] with the specified color to be copy-pasted into your code. After it was copy pasted you don't need to use [colorCnv] any more. You can just copy paste from your code. For now you must manually remove the _$0-cnv_ receive from the [cnv] until i figure a better approach.

### [labelCnv]

![[easyflow/labelCnv]](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/labelCnvDemo.png)

this object creates internally an [cnv] with the label provided as an argument. The background and label color can also be passed as arguments. After creating the abstraction you can copy-paste the [cnv] into your code. After it was copy pasted you might want to use [labelCnv] because it resizes automatically to fit the size of your label. For now you must manually remove the _$0-cnv_ receive from the [cnv] until i figure a better approach.


### [colorCirc]

![[easyflow/colorCirc]](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/colorCircDemo.png)

this object creates internally an [cnv] with a white background and a Circular label with the specified color to be copy-pasted into your code. After it was copy pasted you don't need to use [colorTnv] any more. You can just copy paste from your code. For now you must manually remove the _$0-cnv_ receive from the [cnv] until i figure a better approach.


### [colorTri]

![[easyflow/colortri]](https://github.com/HenriAugusto/easyflow/blob/master/wikiFiles/colorTriDemo.png)

this object creates internally an [cnv] with a white background and a triangular label with the specified color to be copy-pasted into your code. After it was copy pasted you don't need to use [colorTnv] any more. You can just copy paste from your code. For now you must manually remove the _$0-cnv_ receive from the [cnv] until i figure a better approach.


### [colorSyntax]

this object is used internally to parse the arguments you provide to the objects above and output the right color. You can see it's help file for more information.

### [guilla/colorPicker]

Although this is **NOT** an object from the easyflow library (see [guilla](https://github.com/HenriAugusto/guilla)) it might be useful to set colors rapidly from inside PD.

![[guilla/colorPicker]](https://github.com/HenriAugusto/guilla/blob/master/images/colorPickerDemo.gif)