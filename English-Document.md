Install `MessageWindowWPF` nuget package.

# Current types
- [MessageBox](##MessageBox)
- [InputBox](##InputBox)
- [Prompt](##Prompt)
- [Toast](##Toast)

## MessageBox 
![MessageBox](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/MessageBox1.jpg)       
      
Except for the absence of the MessageBoxOptions parameter, all other features are seamlessly integrated with the original version.   

Set global using to replace all Messagebox:
```c#
global using MessageBox = MessageWindowWPF.MessageBox;
```
Or just replace in one script:
```c#
using MessageBox = MessageWindowWPF.MessageBox; //Just add the namespace

  MessageBox.Show("Message!");
  MessageBox.Show("Message2!", "Tip", MessageBoxButton.OK, MessageBoxImage.Information);
```

![MessageBox-richtext](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/MessageBox3.jpg)     
If you want to display rich text, you can also just pass in the parameters:
```c#
using MessageBox = MessageWindowWPF.MessageBox; 

  List<Inline> inlines = new List<Inline>();
  inlines.Add(new Run("normal text. "));
  inlines.Add(new Run("red text.") { Foreground = Brushes.Red });
  MessageBox.Show(inlines, "Tip", MessageBoxButton.OK, MessageBoxImage.Information);
```

Some configurations can also be customized:
```c#
using MessageWindowWPF;
using MessageBox = MessageWindowWPF.MessageBox;

  MessageSetting.NoSystemHeader = MessageSetting.WithCornerRadius = true; //Without system title bar, and change to rounded corners
  MessageSetting.UseDarkTheme = true;//set dark or light theme. Default is light theme.
  //MessageSetting.CustomColor = new MessageSetting.CustomColorData() { WindowText = Colors.Red };//even control text, background and other color
  MessageBox.Show("Message!", "Tip", MessageBoxButton.OK, MessageBoxImage.Information);
```

## InputBox
![InputBox](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/InputBox1.jpg)      

Input box similar to VB's component.
```c#
using MessageWindowWPF;

  InputBox inputBox = new InputBox();
  if (inputBox.ShowDialog("Write Something:", "Title") == true)
    Console.WriteLine(inputBox.value);
```
Function: `inputBox.ShowDialog(string message = null, string title = null, string defaultValue = null)`, return bool?.

Some configurations can also be customized:
```c#
using MessageWindowWPF;

  MessageSetting.NoSystemHeader = MessageSetting.WithCornerRadius = true;
  MessageSetting.UseDarkTheme = true;
  //MessageSetting.CustomColor = new MessageSetting.CustomColorData() { WindowText = Colors.Red };
  InputBox inputBox = new InputBox();
  if (inputBox.ShowDialog("Write Something:", "Title") == true)
    Console.WriteLine(inputBox.value);
```

## Prompt
![Prompt](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/Prompt1.jpg)      

Fade-in and fade-out cues, support countdown and double click to close.
```c#
using MessageWindowWPF;

  Prompt.Show("Show text");
```
Function: `Prompt.Show(string content, double liveSeconds = 3, Window owner = null, Point? point = null, Color? backColor = null)`, return Window.    
When the parameter value of "liveSeconds" <= 0, the window will be displayed until it is closed by double-clicking.    
     
![Prompt-richtext](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/Prompt3.jpg)     
If you want to display rich text, you can also just pass in the parameters:
```c#
using MessageWindowWPF;

  List<Inline> inlines = new List<Inline>();
  inlines.Add(new Run("normal text. "));
  inlines.Add(new Run("red text.") { Foreground = Brushes.Red });
  Prompt.Show(inlines);
```

Custom configurations only have an effect on the color, but the color parameter of the function has a higher priority:
```c#
using MessageWindowWPF;
  MessageSetting.UseDarkTheme = true;
  MessageSetting.CustomColor = new MessageSetting.CustomColorData() { WindowText = Colors.Red };
  Prompt.Show("Show text");
```

## Toast
![Toast-long](https://github.com/tp1415926535/MessageWindowWPF/blob/master/ScreenShot/Toast-long.png)   
Notification in the bottom right corner of the desktop, imitating the default notification of the Windows system.
*(Due to Microsoft's official UWP package forcing the specification of Windows version and causing issues with publishing a single exe, I implemented this notification on my own)*
```c#
using MessageWindowWPF;

var toastData = new ToastData()
{
    Title = "Application name",
    Header = "Notification prompt title",
    //Icon = new BitmapImage(new Uri("/Resouces/logo.png", UriKind.RelativeOrAbsolute)),
};
toastData.Contents.Add("Notification Details");
ToastWindow.Show(toastData);
```
`ToastData` contains all display content, and the field descriptions are as follows:
- Time：create time string
- Icon：application icon
- Title：application name
- Header：Notification title
- Contents：String list, each item represents a line
- HeadImage：displayed above the title
- BodyImage：displayed below the content and above the button.
- Buttons：Button text and corresponding events, each button is evenly distributed in width
- CustomAudioPath：Customize the path for playing sound effects
- Duration：Notification duration, default is 7 seconds. If it is less than or equal to 0, it will always be displayed until manually turned off
- Mute：Notify whether to mute

You can also customize some configurations：
```csharp
//dark theme
MessageSetting.UseDarkTheme = true;

//The maximum number of notifications displayed simultaneously exceeds the queue waiting time. If it is less than or equal to 0, there is no limit
MessageSetting.ToastMaxCount = 3;

//Latest notification display at the bottom, contrary to the default behavior of the Windows system
MessageSetting.ToastLatestAtBottom = true;

//Allow double clicking notifications to close
MessageSetting.ToastDoubleClickClose = true;
```


# Additional information
* Because there are only four buttons, the current text only comes with Chinese and English. 
The default is displayed in the current language. Alternatively, you can set it manually by changing the value of **"MessageSetting.settings.UIculture"**. 

# Version   
* v2.0.0 2025/04/22 Added a notification in the bottom right corner of the desktop imitating the Windows system. Style code optimization, unification, and adjustment.
* v1.2.0 2025/03/21 Fix a static variable that causes a problem with the result of closing the window directly.
* v1.1.0 2022/11/06 added support for light and dark themes, simplified settings, and allowed for full customization of colors.
* v1.0.0 2022/12/07 Basic features. 