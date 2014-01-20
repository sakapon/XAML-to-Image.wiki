#### Basic Operations
See [First Steps](First-Steps) at the beginning.

#### Settings
There are some settings on MainWindow.xaml:
* **File name** indicates a basis of names of image files. The extension must be any one of the following:
  * .png
  * .bmp
  * .gif
  * .jpeg, .jpg, .jpe
  * .tiff, .tif
  * .wdp, .hdp
  * .ico

  The value is given by FileNameText.Text property.
* **Black version** indicates whether this app creates black version of images, that is, images with blackened shapes.  
  The value is given by CreateBlackCheck.IsChecked property.
* **Image sizes** indicates a variety of sizes of image files.  
  The values are given by ImageSizeList.Items property. Each item must be a value of Size structure.

![Blend-Settings](https://raw.github.com/sakapon/XAML-to-Image/master/Images/Preview/Blend-Settings.png)

The output is shown below:  
![Output-mic](https://raw.github.com/sakapon/XAML-to-Image/master/Images/Preview/Output-mic.png)

#### Design Images
You can design images as you like, on the Canvas named "MainCanvas".  
![Blend-mic](https://raw.github.com/sakapon/XAML-to-Image/master/Images/Preview/Blend-mic.png)

The following sample shows some variations:
* Sets both Width and Height of the parent Border to 300.
* Sets Background of MainCanvas to White.
* Uses an existing image file.

![Blend-Slimeknight](https://raw.github.com/sakapon/XAML-to-Image/master/Images/Preview/Blend-Slimeknight.png)

The output is shown below:  
![Output-Slimeknight](https://raw.github.com/sakapon/XAML-to-Image/master/Images/Preview/Output-Slimeknight.png)

#### Sample Files
The files of samples shown above are saved to [Images](https://github.com/sakapon/XAML-to-Image/tree/master/Images).
