The Error Component is used to give the user a friendly error about anything that went wrong when during an initiating an asynchronous action.

## Usage
To use the component, we should implement an action "openError" which will launch the Error component into the foreground. This is a similar approach to handling the state of the dialogs and dropdowns. The primary difference is that when the Error component comes into the foreground, any dialogs/dropdowns in the background will not close by default.

## Mockups
The layout for the Error component will look the same on all screen sizes. On smaller screens, the width may need to shrink. In that case the text will wrap as necessary which will increase the height of the component.<br/>
![Error-Full](https://user-images.githubusercontent.com/39068407/93714312-f965a400-fb1e-11ea-8cc5-3d85f9abb4e8.png)