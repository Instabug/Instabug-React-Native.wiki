<a name="module_Instabug"></a>

## Instabug
Instabug


* [Instabug](#module_Instabug)
    * _static_
        * [.invocationEvent](#module_Instabug.invocationEvent) : <code>enum</code>
        * [.dismissType](#module_Instabug.dismissType) : <code>enum</code>
        * [.reportType](#module_Instabug.reportType) : <code>enum</code>
        * [.invocationMode](#module_Instabug.invocationMode) : <code>enum</code>
        * [.locale](#module_Instabug.locale) : <code>enum</code>
        * [.colorTheme](#module_Instabug.colorTheme) : <code>enum</code>
        * [.rectEdge](#module_Instabug.rectEdge) : <code>enum</code>
        * [.strings](#module_Instabug.strings) : <code>enum</code>
        * [.startWithToken(token, invocationEvent)](#module_Instabug.startWithToken)
        * [.invoke()](#module_Instabug.invoke)
        * [.invokeWithInvocationMode(invocationMode)](#module_Instabug.invokeWithInvocationMode)
        * [.dismiss()](#module_Instabug.dismiss)
        * [.setFileAttachment(fileLocation)](#module_Instabug.setFileAttachment)
        * [.setUserData(userData)](#module_Instabug.setUserData)
        * [.IBGLog(log)](#module_Instabug.IBGLog)
        * [.setUserStepsEnabled(isUserStepsEnabled)](#module_Instabug.setUserStepsEnabled)
        * [.setPreSendingHandler(preSendingHandler)](#module_Instabug.setPreSendingHandler)
        * [.setPreInvocationHandler(preInvocationHandler)](#module_Instabug.setPreInvocationHandler)
        * [.setPostInvocatioHandler(postInvocationHandler)](#module_Instabug.setPostInvocatioHandler)
        * [.showIntroMessage()](#module_Instabug.showIntroMessage)
        * [.setUserEmail(userEmail)](#module_Instabug.setUserEmail)
        * [.setUserName(userName)](#module_Instabug.setUserName)
        * [.setWillSkipScreenshotAnnotation(willSkipeScreenshotAnnotation)](#module_Instabug.setWillSkipScreenshotAnnotation)
        * [.getUnreadMessagesCount(messageCountCallback)](#module_Instabug.getUnreadMessagesCount)
        * [.setInvocationEvent(invocationEvent)](#module_Instabug.setInvocationEvent)
        * [.setPushNotificationsEnabled(isPushNotificationEnabled)](#module_Instabug.setPushNotificationsEnabled)
        * [.setEmailFieldRequired(isEmailFieldRequired)](#module_Instabug.setEmailFieldRequired)
        * [.setCommentFieldRequired(isCommentFieldRequired)](#module_Instabug.setCommentFieldRequired)
        * [.setShakingThresholdForiPhone(iPhoneShakingThreshold, iPadShakingThreshold)](#module_Instabug.setShakingThresholdForiPhone)
        * [.setFloatingButtonEdge(floatingButtonEdge, offsetFromTop)](#module_Instabug.setFloatingButtonEdge)
        * [.setLocale(locale)](#module_Instabug.setLocale)
        * [.setIntroMessageEnabled(isIntroMessageEnabled)](#module_Instabug.setIntroMessageEnabled)
        * [.setColorTheme({colorTheme))](#module_Instabug.setColorTheme)
        * [.setPrimaryColor(color)](#module_Instabug.setPrimaryColor)
        * [.appendTags(tags)](#module_Instabug.appendTags)
        * [.resetTags()](#module_Instabug.resetTags)
        * [.getTags(tagsCallback)](#module_Instabug.getTags)
        * [.setStringToKey(string, key)](#module_Instabug.setStringToKey)
        * [.setAttachmentTypesEnabled(screenShot, extraScreenShot, galleryImage, voiceNote, screenRecording)](#module_Instabug.setAttachmentTypesEnabled)
        * [.setChatNotificationEnabled(isChatNotificationEnabled)](#module_Instabug.setChatNotificationEnabled)
        * [.setOnNewMessageHandler(onNewMessgaeHandler)](#module_Instabug.setOnNewMessageHandler)
        * [.setPromptOptions(bugReportEnabled, feedbackEnabled, chatEnabled)](#module_Instabug.setPromptOptions)
        * [.isInstabugNotification(dict, isInstabugNotificationCallback)](#module_Instabug.isInstabugNotification)
    * _inner_
        * [~preSendingHandler](#module_Instabug..preSendingHandler) : <code>function</code>
        * [~preSendingHandler](#module_Instabug..preSendingHandler) : <code>function</code>
        * [~postInvocationHandler](#module_Instabug..postInvocationHandler) : <code>function</code>
        * [~messageCountCallback](#module_Instabug..messageCountCallback) : <code>function</code>
        * [~tagsCallback](#module_Instabug..tagsCallback) : <code>function</code>
        * [~onNewMessgaeHandler](#module_Instabug..onNewMessgaeHandler) : <code>function</code>
        * [~isInstabugNotificationCallback](#module_Instabug..isInstabugNotificationCallback) : <code>function</code>

<a name="module_Instabug.invocationEvent"></a>

### Instabug.invocationEvent : <code>enum</code>
The event used to invoke the feedback form

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| none | <code>number</code> | <code>Instabug.invocationEventNone</code> | 
| shake | <code>number</code> | <code>Instabug.invocationEventShake</code> | 
| screenshot | <code>number</code> | <code>Instabug.invocationEventScreenshot</code> | 
| twoFingersSwipe | <code>number</code> | <code>Instabug.invocationEventTwoFingersSwipe</code> | 
| rightEdgePan | <code>number</code> | <code>Instabug.invocationEventRightEdgePan</code> | 
| floatingButton | <code>number</code> | <code>Instabug.invocationEventFloatingButton</code> | 

<a name="module_Instabug.dismissType"></a>

### Instabug.dismissType : <code>enum</code>
Type of SDK dismiss

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| submit | <code>number</code> | <code>Instabug.dismissTypeSubmit</code> | 
| cancel | <code>number</code> | <code>Instabug.dismissTypeCancel</code> | 
| addAttachment | <code>number</code> | <code>Instabug.dismissTypeAddAttachment</code> | 

<a name="module_Instabug.reportType"></a>

### Instabug.reportType : <code>enum</code>
Type of report to be submit

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| bug | <code>number</code> | <code>Instabug.reportTypeBug</code> | 
| feedback | <code>number</code> | <code>Instabug.reportTypeFeedback</code> | 

<a name="module_Instabug.invocationMode"></a>

### Instabug.invocationMode : <code>enum</code>
The mode used upon invocating the SDK

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| NA | <code>number</code> | <code>Instabug.invocationModeNA</code> | 
| newBug | <code>number</code> | <code>Instabug.invocationModeNewBug</code> | 
| newFeedback | <code>number</code> | <code>Instabug.invocationModeNewFeedback</code> | 
| newChat | <code>number</code> | <code>Instabug.invocationModeNewChat</code> | 
| chatsList | <code>number</code> | <code>Instabug.invocationModeChatsList</code> | 

<a name="module_Instabug.locale"></a>

### Instabug.locale : <code>enum</code>
The supported locales

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| arabic | <code>number</code> | <code>Instabug.localeArabic</code> | 
| chineseSimplified | <code>number</code> | <code>Instabug.localeChineseSimplified</code> | 
| chineseTraditional | <code>number</code> | <code>Instabug.localeChineseTraditional</code> | 
| czech | <code>number</code> | <code>Instabug.localeCzech</code> | 
| danish | <code>number</code> | <code>Instabug.localeDanish</code> | 
| english | <code>number</code> | <code>Instabug.localeEnglish</code> | 
| french | <code>number</code> | <code>Instabug.localeFrench</code> | 
| german | <code>number</code> | <code>Instabug.localeGerman</code> | 
| italian | <code>number</code> | <code>Instabug.localeItalian</code> | 
| japanese | <code>number</code> | <code>Instabug.localeJapanese</code> | 
| polish | <code>number</code> | <code>Instabug.localePolish</code> | 
| portugueseBrazil | <code>number</code> | <code>Instabug.localePortugueseBrazil</code> | 
| russian | <code>number</code> | <code>Instabug.localeRussian</code> | 
| spanish | <code>number</code> | <code>Instabug.localeSpanish</code> | 
| swedish | <code>number</code> | <code>Instabug.localeSwedish</code> | 
| turkish | <code>number</code> | <code>Instabug.localeTurkish</code> | 

<a name="module_Instabug.colorTheme"></a>

### Instabug.colorTheme : <code>enum</code>
The color theme of the different UI elements

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| light | <code>number</code> | <code>Instabug.colorThemeLight</code> | 
| dark | <code>number</code> | <code>Instabug.colorThemeDark</code> | 

<a name="module_Instabug.rectEdge"></a>

### Instabug.rectEdge : <code>enum</code>
Rectangle edges

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| minX | <code>number</code> | <code>Instabug.rectMinXEdge</code> | 
| minY | <code>number</code> | <code>Instabug.rectMinYEdge</code> | 
| maxX | <code>number</code> | <code>Instabug.rectMaxXEdge</code> | 
| maxY | <code>number</code> | <code>Instabug.rectMaxYEdge</code> | 

<a name="module_Instabug.strings"></a>

### Instabug.strings : <code>enum</code>
Instabug strings

**Kind**: static enum of <code>[Instabug](#module_Instabug)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| shakeHint | <code>number</code> | <code>Instabug.shakeHint</code> | 
| swipeHint | <code>number</code> | <code>Instabug.swipeHint</code> | 
| edgeSwipeStartHint | <code>number</code> | <code>Instabug.edgeSwipeStartHint</code> | 
| startAlertText | <code>number</code> | <code>Instabug.startAlertText</code> | 
| invalidEmailMessage | <code>number</code> | <code>Instabug.invalidEmailMessage</code> | 
| invalidEmailTitle | <code>number</code> | <code>Instabug.invalidEmailTitle</code> | 
| invalidCommentMessage | <code>number</code> | <code>Instabug.invalidCommentMessage</code> | 
| invalidCommentTitle | <code>number</code> | <code>Instabug.invalidCommentTitle</code> | 
| invocationHeader | <code>number</code> | <code>Instabug.invocationHeader</code> | 
| talkToUs | <code>number</code> | <code>Instabug.talkToUs</code> | 
| reportBug | <code>number</code> | <code>Instabug.reportBug</code> | 
| reportFeedback | <code>number</code> | <code>Instabug.reportFeedback</code> | 
| emailFieldHint | <code>number</code> | <code>Instabug.emailFieldHint</code> | 
| commentFieldHintForBugReport | <code>number</code> | <code>Instabug.commentFieldHintForBugReport</code> | 
| commentFieldHintForFeedback | <code>number</code> | <code>Instabug.commentFieldHintForFeedback</code> | 
| addVideoMessage | <code>number</code> | <code>Instabug.addVideoMessage</code> | 
| addVoiceMessage | <code>number</code> | <code>Instabug.addVoiceMessage</code> | 
| addImageFromGallery | <code>number</code> | <code>Instabug.addImageFromGallery</code> | 
| addExtraScreenshot | <code>number</code> | <code>Instabug.addExtraScreenshot</code> | 
| audioRecordingPermissionDeniedTitle | <code>number</code> | <code>Instabug.audioRecordingPermissionDeniedTitle</code> | 
| audioRecordingPermissionDeniedMessage | <code>number</code> | <code>Instabug.audioRecordingPermissionDeniedMessage</code> | 
| microphonePermissionAlertSettingsButtonText | <code>number</code> | <code>Instabug.microphonePermissionAlertSettingsButtonText</code> | 
| recordingMessageToHoldText | <code>number</code> | <code>Instabug.recordingMessageToHoldText</code> | 
| recordingMessageToReleaseText | <code>number</code> | <code>Instabug.recordingMessageToReleaseText</code> | 
| conversationsHeaderTitle | <code>number</code> | <code>Instabug.conversationsHeaderTitle</code> | 
| screenshotHeaderTitle | <code>number</code> | <code>Instabug.screenshotHeaderTitle</code> | 
| chatsNoConversationsHeadlineText | <code>number</code> | <code>Instabug.chatsNoConversationsHeadlineText</code> | 
| doneButtonText | <code>number</code> | <code>Instabug.doneButtonText</code> | 
| okButtonText | <code>number</code> | <code>Instabug.okButtonText</code> | 
| cancelButtonText | <code>number</code> | <code>Instabug.cancelButtonText</code> | 
| thankYouText | <code>number</code> | <code>Instabug.thankYouText</code> | 
| audio | <code>number</code> | <code>Instabug.audio</code> | 
| video | <code>number</code> | <code>Instabug.video</code> | 
| image | <code>number</code> | <code>Instabug.image</code> | 
| chatsHeaderTitle | <code>number</code> | <code>Instabug.chatsHeaderTitle</code> | 
| team | <code>number</code> | <code>Instabug.team</code> | 
| messageNotification | <code>number</code> | <code>Instabug.messageNotification</code> | 
| messagesNotifiactionAndOthers | <code>number</code> | <code>Instabug.messagesNotifiactionAndOthers</code> | 

<a name="module_Instabug.startWithToken"></a>

### Instabug.startWithToken(token, invocationEvent)
Starts the SDK.
This is the main SDK method that does all the magic. This is the only
method that SHOULD be called.
Should be called in constructor of the app registery component

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| token | <code>string</code> | The token that identifies the app, you can find it on your dashboard. |
| invocationEvent | <code>invocationEvent</code> | The event that invokes the SDK's UI. |

<a name="module_Instabug.invoke"></a>

### Instabug.invoke()
Invokes the SDK manually with the default invocation mode.
Shows a view that asks the user whether they want to start a chat, report
a problem or suggest an improvement.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.invokeWithInvocationMode"></a>

### Instabug.invokeWithInvocationMode(invocationMode)
Invokes the SDK with a specific mode.
Invokes the SDK and show a specific view, instead of showing a prompt for
users to choose from.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| invocationMode | <code>invocationMode</code> | Specifies which mode the SDK is going to start with. |

<a name="module_Instabug.dismiss"></a>

### Instabug.dismiss()
Dismisses any Instabug views that are currently being shown.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.setFileAttachment"></a>

### Instabug.setFileAttachment(fileLocation)
Attaches a file to each report being sent.
A new copy of the file at fileLocation will be attached with each bug
report being sent.
Each call to this method overrides the file to be attached.
The file has to be available locally at the provided path.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| fileLocation | <code>string</code> | Path to a file that's going to be attached to each report. |

<a name="module_Instabug.setUserData"></a>

### Instabug.setUserData(userData)
Attaches user data to each report being sent.
Each call to this method overrides the user data to be attached.
Maximum size of the string is 1,000 characters.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userData | <code>string</code> | A string to be attached to each report, with a maximum size of 1,000 characters. |

<a name="module_Instabug.IBGLog"></a>

### Instabug.IBGLog(log)
Adds custom logs that will be sent with each report.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| log | <code>string</code> | Message to be logged. |

<a name="module_Instabug.setUserStepsEnabled"></a>

### Instabug.setUserStepsEnabled(isUserStepsEnabled)
Sets whether the SDK is tracking user steps or not.
Enabling user steps would give you an insight on the scenario a user has
performed before encountering a bug or a crash. User steps are attached
with each report being sent.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isUserStepsEnabled | <code>boolean</code> | A boolean to set user steps tracking to being enabled or disabled. |

<a name="module_Instabug.setPreSendingHandler"></a>

### Instabug.setPreSendingHandler(preSendingHandler)
Sets a block of code to be executed before sending each report.
This block is executed in the background before sending each report. Could
be used for attaching logs and extra data to reports.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| preSendingHandler | <code>preSendingHandler</code> | A callback that gets executed before sending each bug report. |

<a name="module_Instabug.setPreInvocationHandler"></a>

### Instabug.setPreInvocationHandler(preInvocationHandler)
Sets a block of code to be executed just before the SDK's UI is presented.
This block is executed on the UI thread. Could be used for performing any 
UI changes before the SDK's UI is shown.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| preInvocationHandler | <code>preInvocationHandler</code> | A callback that gets executed before invoking the SDK |

<a name="module_Instabug.setPostInvocatioHandler"></a>

### Instabug.setPostInvocatioHandler(postInvocationHandler)
Sets a block of code to be executed right after the SDK's UI is dismissed.
This block is executed on the UI thread. Could be used for performing any
UI changes after the SDK's UI is dismissed.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| postInvocationHandler | <code>postInvocationHandler</code> | A callback to get executed after dismissing the SDK. |

<a name="module_Instabug.showIntroMessage"></a>

### Instabug.showIntroMessage()
Present a view that educates the user on how to invoke the SDK with the
currently set invocation event.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.setUserEmail"></a>

### Instabug.setUserEmail(userEmail)
Sets the default value of the user's email and hides the email field
from the reporting UI.
Defaults to an empty string.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userEmail | <code>string</code> | An email address to be set as the user's email. |

<a name="module_Instabug.setUserName"></a>

### Instabug.setUserName(userName)
Sets the default value of the user's name to be included with all reports.
Defaults to an empty string.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| userName | <code>string</code> | Name of the user to be set. |

<a name="module_Instabug.setWillSkipScreenshotAnnotation"></a>

### Instabug.setWillSkipScreenshotAnnotation(willSkipeScreenshotAnnotation)
Enables/disables screenshot view when reporting a bug/improvement.
By default, screenshot view is shown when reporting a bug, but not when
sending feedback.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| willSkipeScreenshotAnnotation | <code>boolean</code> | sets whether screenshot view is shown or not. Passing YES will show screenshot view for both feedback and bug reporting, while passing NO will disable it for both. |

<a name="module_Instabug.getUnreadMessagesCount"></a>

### Instabug.getUnreadMessagesCount(messageCountCallback)
Returns the number of unread messages the user currently has.
Use this method to get the number of unread messages the user
has, then possibly notify them about it with your own UI.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| messageCountCallback | <code>messageCountCallback</code> | callback with argument  Notifications count, or -1 incase the SDK has not been initialized. |

<a name="module_Instabug.setInvocationEvent"></a>

### Instabug.setInvocationEvent(invocationEvent)
Sets the event that invoke the feedback form.
Default is set by `Instabug.startWithToken`.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| invocationEvent | <code>invocattionEvent</code> | Event that invokes the feedback form. |

<a name="module_Instabug.setPushNotificationsEnabled"></a>

### Instabug.setPushNotificationsEnabled(isPushNotificationEnabled)
Enables/disables the use of push notifications in the SDK.
Defaults to YES.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isPushNotificationEnabled | <code>boolean</code> | A boolean to indicate whether push notifications are enabled or disabled. |

<a name="module_Instabug.setEmailFieldRequired"></a>

### Instabug.setEmailFieldRequired(isEmailFieldRequired)
Sets whether users are required to enter an email address or not when
sending reports.
Defaults to YES.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isEmailFieldRequired | <code>boolean</code> | A boolean to indicate whether email field is required or not. |

<a name="module_Instabug.setCommentFieldRequired"></a>

### Instabug.setCommentFieldRequired(isCommentFieldRequired)
Sets whether users are required to enter a comment or not when sending reports.
Defaults to NO.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isCommentFieldRequired | <code>boolean</code> | A boolean to indicate whether comment field is required or not. |

<a name="module_Instabug.setShakingThresholdForiPhone"></a>

### Instabug.setShakingThresholdForiPhone(iPhoneShakingThreshold, iPadShakingThreshold)
Sets the threshold value of the shake gesture for iPhone/iPod Touch and iPad.
Default for iPhone is 2.5.
Default for iPad is 0.6.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iPhoneShakingThreshold | <code>number</code> | Threshold for iPhone. |
| iPadShakingThreshold | <code>number</code> | Threshold for iPad. |

<a name="module_Instabug.setFloatingButtonEdge"></a>

### Instabug.setFloatingButtonEdge(floatingButtonEdge, offsetFromTop)
Sets the default edge and offset from the top at which the floating button
will be shown. Different orientations are already handled.
Default for `floatingButtonEdge` is `rectEdge.maxX`.
Default for `floatingButtonOffsetFromTop` is 50

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| floatingButtonEdge | <code>rectEdge</code> | `maxX` to show on the right, or `minX` to show on the left. |
| offsetFromTop | <code>numnber</code> | floatingButtonOffsetFromTop Top offset for floating button. |

<a name="module_Instabug.setLocale"></a>

### Instabug.setLocale(locale)
Sets the SDK's locale.
Use to change the SDK's UI to different language.
Defaults to the device's current locale.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| locale | <code>locale</code> | A locale to set the SDK to. |

<a name="module_Instabug.setIntroMessageEnabled"></a>

### Instabug.setIntroMessageEnabled(isIntroMessageEnabled)
Sets whether the intro message that gets shown on launching the app is
enabled or not.
Defaults to YES.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isIntroMessageEnabled | <code>boolean</code> | A boolean to indicate whether the intro message is enabled or not. |

<a name="module_Instabug.setColorTheme"></a>

### Instabug.setColorTheme({colorTheme))
Sets the color theme of the SDK's whole UI.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| {colorTheme) | colorTheme An `colorTheme` to set the SDK's UI to. |

<a name="module_Instabug.setPrimaryColor"></a>

### Instabug.setPrimaryColor(color)
Sets the primary color of the SDK's UI.
Sets the color of UI elements indicating interactivity or call to action.
To use, import processColor and pass to it with argument the color hex
as argument.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| color | <code>color</code> | A color to set the UI elements of the SDK to. |

<a name="module_Instabug.appendTags"></a>

### Instabug.appendTags(tags)
Appends a set of tags to previously added tags of reported feedback,
bug or crash.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| tags | <code>Array.&lt;string&gt;</code> | An array of tags to append to current tags. |

<a name="module_Instabug.resetTags"></a>

### Instabug.resetTags()
Manually removes all tags of reported feedback, bug or crash.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.getTags"></a>

### Instabug.getTags(tagsCallback)
Gets all tags of reported feedback, bug or crash.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| tagsCallback | <code>tagsCallback</code> | callback with argument tags of reported feedback, bug or crash. |

<a name="module_Instabug.setStringToKey"></a>

### Instabug.setStringToKey(string, key)
Overrides any of the strings shown in the SDK with custom ones.
Allows you to customize any of the strings shown to users in the SDK.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| string | <code>string</code> | String value to override the default one. |
| key | <code>strings</code> | Key of string to override. |

<a name="module_Instabug.setAttachmentTypesEnabled"></a>

### Instabug.setAttachmentTypesEnabled(screenShot, extraScreenShot, galleryImage, voiceNote, screenRecording)
Sets whether attachments in bug reporting and in-app messaging are enabled or not.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| screenShot | <code>boolean</code> | A boolean to enable or disable screenshot attachments. |
| extraScreenShot | <code>boolean</code> | A boolean to enable or disable extra screenshot attachments. |
| galleryImage | <code>boolean</code> | A boolean to enable or disable gallery image attachments. In iOS 10+,NSPhotoLibraryUsageDescription should be set in info.plist to enable gallery image attachments. |
| voiceNote | <code>boolean</code> | A boolean to enable or disable voice note attachments. In iOS 10+, NSMicrophoneUsageDescription should be set in info.plist to enable voiceNote attachments. |
| screenRecording | <code>boolean</code> | A boolean to enable or disable screen recording attachments. |

<a name="module_Instabug.setChatNotificationEnabled"></a>

### Instabug.setChatNotificationEnabled(isChatNotificationEnabled)
Enables/disables showing in-app notifications when the user receives a
new message.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isChatNotificationEnabled | <code>boolean</code> | A boolean to set whether notifications are enabled or disabled. |

<a name="module_Instabug.setOnNewMessageHandler"></a>

### Instabug.setOnNewMessageHandler(onNewMessgaeHandler)
Sets a block of code that gets executed when a new message is received.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| onNewMessgaeHandler | <code>onNewMessgaeHandler</code> | A callback that gets  executed when a new message is received. |

<a name="module_Instabug.setPromptOptions"></a>

### Instabug.setPromptOptions(bugReportEnabled, feedbackEnabled, chatEnabled)
Enables/disables prompt options when SDK is invoked.
When only a single option is enabled, it become the default invocation mode.
If all options are disabled, bug reporting becomes the default invocation mode.
By default, all three options are enabled.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| bugReportEnabled | <code>boolean</code> | A boolean to indicate whether bug reports are enabled or disabled. |
| feedbackEnabled | <code>boolean</code> | A boolean to indicate whether feedback is  enabled or disabled. |
| chatEnabled | <code>boolean</code> | A boolean to indicate whether chat is enabled  or disabled. |

<a name="module_Instabug.isInstabugNotification"></a>

### Instabug.isInstabugNotification(dict, isInstabugNotificationCallback)
Checks if a notification is from Instabug.
If you are using push notifications, use this method to check whether an
incoming notification is from Instabug or not. If this method returns YES,
you should call didReceiveRemoteNotification: to let the Instabug handle
the notification. Otherwise, handle the notification on your own.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| dict | <code>Object</code> | Notification's userInfo |
| isInstabugNotificationCallback | <code>isInstabugNotificationCallback</code> | callback with argument isInstabugNotification |

<a name="module_Instabug..preSendingHandler"></a>

### Instabug~preSendingHandler : <code>function</code>
A callback that gets executed before sending each bug report.

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug..preSendingHandler"></a>

### Instabug~preSendingHandler : <code>function</code>
Sets a block of code to be executed just before the SDK's UI is presented.
This block is executed on the UI thread. Could be used for performing any 
UI changes before the SDK's UI is shown.

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug..postInvocationHandler"></a>

### Instabug~postInvocationHandler : <code>function</code>
A callback that gets executed after the SDK's UI is dismissed.

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| dismissType | <code>dismissType</code> | How the SDK was dismissed. |
| reportType | <code>reportType</code> | Type of report that has been sent. Will be set  to IBGReportTypeBug in case the SDK has been dismissed without selecting a  report type, so you might need to check issueState before reportType |

<a name="module_Instabug..messageCountCallback"></a>

### Instabug~messageCountCallback : <code>function</code>
return callback

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  
**Param{number}**: responseCount Notifications count, or -1 incase the SDK has 
not been initialized.  
<a name="module_Instabug..tagsCallback"></a>

### Instabug~tagsCallback : <code>function</code>
return callback

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| tags | <code>Array.&lt;string&gt;</code> | of reported feedback, bug or crash. |

<a name="module_Instabug..onNewMessgaeHandler"></a>

### Instabug~onNewMessgaeHandler : <code>function</code>
A callback that gets executed when a new message is received.

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug..isInstabugNotificationCallback"></a>

### Instabug~isInstabugNotificationCallback : <code>function</code>
return callback

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  

| Param | Type |
| --- | --- |
| isInstabugNotification | <code>boolean</code> | 

