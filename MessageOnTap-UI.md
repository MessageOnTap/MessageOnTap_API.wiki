MessageOnTap renders its contextual user interfaces as "suggestion bubbles" on top of related messages. Plugins can customize the style of the suggestion bubbles through the requests to MessageOnTap core. As shown in the following picture, a plugin can customize the icon, the texts, and the background color of the bubble. Plugins cannot have flexibility in specifying the display position of the "suggestion bubbles" though, to keep overall layout consistency. 

<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/messageontap_ui_bubble.png" width="70%" height="70%"/>

For a similar reason, we have a built-in logic to dismiss bubbles. Users can trigger the bubble to expand for a cancel button, which can be used to dismiss the whole bubble immediately. 

<img src="https://github.com/chentc/MessageOnTap/blob/master/wiki/messageontap_ui_dismiss.png" width="70%" height="70%"/>
