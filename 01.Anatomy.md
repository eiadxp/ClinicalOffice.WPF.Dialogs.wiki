The dialog boxes are shown in side a `ContentControl`. What happens actually is:

![](https://github.com/eiadxp/ClinicalOffice.WPF.Dialogs/blob/master/Images/Image1.jpg )

1. The dialog box will copy the content of the parent into a dummy invisible control, creates a visual brush of that control, and use that brush to paint the old content of parent control as a background to the dialog (it paints it to a Back Most `Border` control.
2. A semi black `Border` is placed over the previous background element to give a look of transparent overlay.
3. The actual dialog is shown over the previous layers. It is composed of: A title bar with close button, content area, and a buttons bar with dialog buttons inside it. Each of the title bar, dialog content, and buttons bar has a simple base class inherited form `UserControl`, this will allow you to simply create a custom style or control template for each part by targeting its control class. Another hidden control here is a `Border' back most control used to apply effects on the dialog like drop shadow effect. We can not apply this effect directly on the dialog parts control because it may cause blur on all the underlying controls (well known issue in WPF with some graphics cards).

The reasons behind using visual brush to paint the old parent content as a background border is: It will keep painting any animation in the old parent content, it will allow us to apply effects (like blur), and it will not get focus using Tab key.

Some of the dialog components has been created in a separate class to allow the developer to style and apply control template for them, other parts are not accessible directly but we exposed most useful properties for them in the `DialogBase' class. Also we have registered some parts names to allow animations on that parts by using `TargetName` property.

Here's a more detailed figure and descriptions:

![](https://github.com/eiadxp/ClinicalOffice.WPF.Dialogs/blob/master/Images/Image2.png)
