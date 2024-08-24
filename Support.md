## DevTools

Developer tools (or simply DevTools) are debugging tools inside browsers that allows users and developers to gather as much information possible to help debug applications and diagnose errors that may happen.

DevTools are easily accessible on Desktop, following will include steps for Microsoft Edge. **Each browser has its own way to enable it**, google is your friend 😉.

On mobile devices it's way more complicated, but if you got the courage that's still possible 💪.

## How to view console errors

1. Open DevTools by pressing <kbd>F12</kbd> (or <kbd>Fn+F12</kbd> if it doesn't work)
1. Open the "Console" tab
1. Errors should be highlighted in red, don't forget to click on the arrow in the top-left corner to show the complete error stacktrace.

Here's what it would look like on Edge, other browsers may have a similar layout.

![DevTools console icon](https://github.com/user-attachments/assets/d672f862-eec1-4c66-9855-026e4bba93bc)

![Error sample](https://github.com/user-attachments/assets/40d34e03-f177-4f96-a412-8313bc894050)

## How to view network requests

1. Open DevTools by pressing <kbd>F12</kbd> (or <kbd>Fn+F12</kbd> if it doesn't work)
1. Select the "Network" tab
1. Adjust filters to improve visibility

Here's what it would look like on Edge, other browsers may have a similar layout.

![DevTools Network steps](https://github.com/VueTorrent/VueTorrent/assets/22910497/8c752629-8a8b-4744-9830-634572b81f86)

When clicking on a row, it will display some more information on the request.

![DevTools request details](https://github.com/VueTorrent/VueTorrent/assets/22910497/0df1c8ed-039f-4128-9140-c04264cf10ca)

To include the maximum amount of information in your report you can include a screenshot of the **headers** and **payload**\* tab.

*The payload tab may not be visible, that means we don't need it
