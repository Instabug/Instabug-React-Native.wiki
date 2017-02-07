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
        * [.setPostInvocationHandler(postInvocationHandler)](#module_Instabug.setPostInvocationHandler)
        * [.showIntroMessage()](#module_Instabug.showIntroMessage)
        * [.setUserEmail(userEmail)](#module_Instabug.setUserEmail)
        * [.setUserName(userName)](#module_Instabug.setUserName)
        * [.setWillSkipScreenshotAnnotation(willSkipScreenshotAnnotation)](#module_Instabug.setWillSkipScreenshotAnnotation)
        * [.getUnreadMessagesCount(messageCountCallback)](#module_Instabug.getUnreadMessagesCount)
        * [.setInvocationEvent(invocationEvent)](#module_Instabug.setInvocationEvent)
        * [.setPushNotificationsEnabled(isPushNotificationEnabled)](#module_Instabug.setPushNotificationsEnabled)
        * [.setEmailFieldRequired(isEmailFieldRequired)](#module_Instabug.setEmailFieldRequired)
        * [.setCommentFieldRequired(isCommentFieldRequired)](#module_Instabug.setCommentFieldRequired)
        * [.setShakingThresholdForIPhone(iPhoneShakingThreshold, iPadShakingThreshold)](#module_Instabug.setShakingThresholdForIPhone)
        * [.setFloatingButtonEdge(floatingButtonEdge, offsetFromTop)](#module_Instabug.setFloatingButtonEdge)
        * [.setLocale(locale)](#module_Instabug.setLocale)
        * [.setIntroMessageEnabled(isIntroMessageEnabled)](#module_Instabug.setIntroMessageEnabled)
        * [.setColorTheme(colorTheme)](#module_Instabug.setColorTheme)
        * [.setPrimaryColor(primaryColor)](#module_Instabug.setPrimaryColor)
        * [.appendTags(tags)](#module_Instabug.appendTags)
        * [.resetTags()](#module_Instabug.resetTags)
        * [.getTags(tagsCallback)](#module_Instabug.getTags)
        * [.setStringToKey(string, key)](#module_Instabug.setStringToKey)
        * [.setAttachmentTypesEnabled(screenshot, extraScreenshot, galleryImage, voiceNote, screenRecording)](#module_Instabug.setAttachmentTypesEnabled)
        * [.setChatNotificationEnabled(isChatNotificationEnabled)](#module_Instabug.setChatNotificationEnabled)
        * [.setOnNewMessageHandler(onNewMessageHandler)](#module_Instabug.setOnNewMessageHandler)
        * [.setPromptOptions(isBugReportingEnabled, isFeedbackReportingEnabled, isChatEnabled)](#module_Instabug.setPromptOptions)
        * [.isInstabugNotification(dict, isInstabugNotificationCallback)](#module_Instabug.isInstabugNotification)
        * [.reportJsException(error, errorIdentifier)](#module_Instabug.reportJsException)
        * [.captureJsErrors()](#module_Instabug.captureJsErrors)
        * [.addFileAttachment(stringURL)](#module_Instabug.addFileAttachment)
        * [.clearFileAttachments()](#module_Instabug.clearFileAttachments)
        * [.setShowEmailField(shouldShowEmailField)](#module_Instabug.setShowEmailField)
        * [.identifyUserWithEmail(email, name)](#module_Instabug.identifyUserWithEmail)
        * [.logOut()](#module_Instabug.logOut)
        * [.setPostSendingDialogEnabled(isPostSendingDialogEnabled)](#module_Instabug.setPostSendingDialogEnabled)
        * [.setReportCategories(titles, name)](#module_Instabug.setReportCategories)
        * [.setViewHierarchyEnabled(viewHierarchyEnabled)](#module_Instabug.setViewHierarchyEnabled)
        * [.logUserEventWithName(name)](#module_Instabug.logUserEventWithName)
        * [.logUserEventWithNameAndParams(name, params)](#module_Instabug.logUserEventWithNameAndParams)
        * [.logVerbose(message)](#module_Instabug.logVerbose)
        * [.logInfo(message)](#module_Instabug.logInfo)
        * [.logDebug(message)](#module_Instabug.logDebug)
        * [.logError(message)](#module_Instabug.logError)
        * [.logWarn(message)](#module_Instabug.logWarn)
        * [.logWTF(message)](#module_Instabug.logWTF)
        * [.clearLogs()](#module_Instabug.clearLogs)
        * [.setUserAttribute(key, value)](#module_Instabug.setUserAttribute)
        * [.getUserAttribute(key, userAttributeCallback)](#module_Instabug.getUserAttribute)
        * [.removeUserAttribute(key)](#module_Instabug.removeUserAttribute)
        * [.getAllUserAttributes(userAttributesCallback)](#module_Instabug.getAllUserAttributes)
        * [.clearAllUserAttributes()](#module_Instabug.clearAllUserAttributes)
    * _inner_
        * [~preSendingHandler](#module_Instabug..preSendingHandler) : <code>function</code>
        * [~preSendingHandler](#module_Instabug..preSendingHandler) : <code>function</code>
        * [~postInvocationHandler](#module_Instabug..postInvocationHandler) : <code>function</code>
        * [~messageCountCallback](#module_Instabug..messageCountCallback) : <code>function</code>
        * [~tagsCallback](#module_Instabug..tagsCallback) : <code>function</code>
        * [~onNewMessgaeHandler](#module_Instabug..onNewMessgaeHandler) : <code>function</code>
        * [~isInstabugNotificationCallback](#module_Instabug..isInstabugNotificationCallback) : <code>function</code>
        * [~userAttributeCallback](#module_Instabug..userAttributeCallback) : <code>function</code>
        * [~userAttributesCallback](#module_Instabug..userAttributesCallback) : <code>function</code>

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
| messagesNotificationAndOthers | <code>number</code> | <code>Instabug.messagesNotificationAndOthers</code> | 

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

<a name="module_Instabug.setPostInvocationHandler"></a>

### Instabug.setPostInvocationHandler(postInvocationHandler)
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

### Instabug.setWillSkipScreenshotAnnotation(willSkipScreenshotAnnotation)
Enables/disables screenshot view when reporting a bug/improvement.
By default, screenshot view is shown when reporting a bug, but not when
sending feedback.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| willSkipScreenshotAnnotation | <code>boolean</code> | sets whether screenshot view is shown or not. Passing YES will show screenshot view for both feedback and bug reporting, while passing NO will disable it for both. |

<a name="module_Instabug.getUnreadMessagesCount"></a>

### Instabug.getUnreadMessagesCount(messageCountCallback)
Returns the number of unread messages the user currently has.
Use this method to get the number of unread messages the user
has, then possibly notify them about it with your own UI.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| messageCountCallback | <code>messageCountCallback</code> | callback with argument Notifications count, or -1 incase the SDK has not been initialized. |

<a name="module_Instabug.setInvocationEvent"></a>

### Instabug.setInvocationEvent(invocationEvent)
Sets the event that invoke the feedback form.
Default is set by `Instabug.startWithToken`.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| invocationEvent | <code>invocationEvent</code> | Event that invokes the feedback form. |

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

<a name="module_Instabug.setShakingThresholdForIPhone"></a>

### Instabug.setShakingThresholdForIPhone(iPhoneShakingThreshold, iPadShakingThreshold)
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
| offsetFromTop | <code>number</code> | floatingButtonOffsetFromTop Top offset for floating button. |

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

### Instabug.setColorTheme(colorTheme)
Sets the color theme of the SDK's whole UI.
the SDK's UI to.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param |
| --- |
| colorTheme | 

<a name="module_Instabug.setPrimaryColor"></a>

### Instabug.setPrimaryColor(primaryColor)
Sets the primary color of the SDK's UI.
Sets the color of UI elements indicating interactivity or call to action.
To use, import processColor and pass to it with argument the color hex
as argument.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| primaryColor | <code>color</code> | A color to set the UI elements of the SDK to. |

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

### Instabug.setAttachmentTypesEnabled(screenshot, extraScreenshot, galleryImage, voiceNote, screenRecording)
Sets whether attachments in bug reporting and in-app messaging are enabled or not.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| screenshot | <code>boolean</code> | A boolean to enable or disable screenshot attachments. |
| extraScreenshot | <code>boolean</code> | A boolean to enable or disable extra screenshot attachments. |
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

### Instabug.setOnNewMessageHandler(onNewMessageHandler)
Sets a block of code that gets executed when a new message is received.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| onNewMessageHandler | <code>onNewMessgaeHandler</code> | A callback that gets executed when a new message is received. |

<a name="module_Instabug.setPromptOptions"></a>

### Instabug.setPromptOptions(isBugReportingEnabled, isFeedbackReportingEnabled, isChatEnabled)
Enables/disables prompt options when SDK is invoked.
When only a single option is enabled, it become the default invocation mode.
If all options are disabled, bug reporting becomes the default invocation mode.
By default, all three options are enabled.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isBugReportingEnabled | <code>boolean</code> | A boolean to indicate whether bug reports are enabled or disabled. |
| isFeedbackReportingEnabled | <code>boolean</code> | A boolean to indicate whether feedback is enabled or disabled. |
| isChatEnabled | <code>boolean</code> | A boolean to indicate whether chat is enabled or disabled. |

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

<a name="module_Instabug.reportJsException"></a>

### Instabug.reportJsException(error, errorIdentifier)
Report a caught exception to Instabug dashboard

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
**Throws**:

- Error if error param type wasn't Error


| Param | Description |
| --- | --- |
| error | the error to be reported |
| errorIdentifier | used to group issues manually reported |

<a name="module_Instabug.captureJsErrors"></a>

### Instabug.captureJsErrors()
Report un-caught exceptions to Instabug dashboard
We don't send exceptions from __DEV__, since it's way too noisy!

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.addFileAttachment"></a>

### Instabug.addFileAttachment(stringURL)
Add file to attached files with each report being sent.
A new copy of the file at fileURL will be attached with each bug report being sent. The file is only copied
at the time of sending the report, so you could safely call this API whenever the file is available on disk, and the copy
attached to your bug reports will always contain that latest changes at the time of sending the report.

Each call to this method adds the file to the files attached, until a maximum of 3 then it overrides the first file. 
The file has to be available locally at the provided path when the report is being sent.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| stringURL | <code>string</code> | Path to a file that's going to be attached to each report. |

<a name="module_Instabug.clearFileAttachments"></a>

### Instabug.clearFileAttachments()
Clear list of files to be attached with each report.
This method doesn't delete any files from the file system. It will just removes them for the list of files
to be attached with each report.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.setShowEmailField"></a>

### Instabug.setShowEmailField(shouldShowEmailField)
Shows/Hides email field.
Defaults to show email field.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| shouldShowEmailField | <code>boolean</code> | true to show the email field, false to hide it. |

<a name="module_Instabug.identifyUserWithEmail"></a>

### Instabug.identifyUserWithEmail(email, name)
It also reset the chats on device to that email and removes user attributes, user data and completed surveys.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
**Summary**: Sets the default value of the user's email and hides the email field from the reporting UI 
and set the user's name to be included with all reports.  

| Param | Type | Description |
| --- | --- | --- |
| email | <code>string</code> | Email address to be set as the user's email. |
| name | <code>string</code> | Name of the user to be set. |

<a name="module_Instabug.logOut"></a>

### Instabug.logOut()
Sets the default value of the user's email to nil and show email field and remove user name from all reports
It also reset the chats on device and removes user attributes, user data and completed surveys.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.setPostSendingDialogEnabled"></a>

### Instabug.setPostSendingDialogEnabled(isPostSendingDialogEnabled)
Sets whether to show a "Thank You" dialog after a bug report is sent or not.
Defaults to YES.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| isPostSendingDialogEnabled | <code>boolean</code> | A boolean to indicate whether the dialog is enabled or not. |

<a name="module_Instabug.setReportCategories"></a>

### Instabug.setReportCategories(titles, name)
Sets an array of report categories to be shown for users to select from before reporting a bug or sending 
feedback.
Use this method to give users a list of choices of categories their bug report or feedback might be related
to. Selected category will be shown as a tag on your dashboard.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| titles | <code>array</code> | titles to be shown in the list. |
| name | <code>array</code> | names of icons to be shown along with titles. Use the same names you would use |

<a name="module_Instabug.setViewHierarchyEnabled"></a>

### Instabug.setViewHierarchyEnabled(viewHierarchyEnabled)
Enables/disables inspect view hierarchy when reporting a bug/feedback.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| viewHierarchyEnabled | <code>boolean</code> | A boolean to set whether view hierarchy are enabled or disabled. |

<a name="module_Instabug.logUserEventWithName"></a>

### Instabug.logUserEventWithName(name)
Logs a user event that happens through the lifecycle of the application.
Logged user events are going to be sent with each report, as well as at the end of a session.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Event name. |

<a name="module_Instabug.logUserEventWithNameAndParams"></a>

### Instabug.logUserEventWithNameAndParams(name, params)
Logs a user event that happens through the lifecycle of the application.
Logged user events are going to be sent with each report, as well as at the end of a session.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Event name. |
| params | <code>Object</code> | An optional dictionary or parameters to be associated with the event. |

<a name="module_Instabug.logVerbose"></a>

### Instabug.logVerbose(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.logInfo"></a>

### Instabug.logInfo(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.logDebug"></a>

### Instabug.logDebug(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.logError"></a>

### Instabug.logError(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.logWarn"></a>

### Instabug.logWarn(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.logWTF"></a>

### Instabug.logWTF(message)
Appends a log message to Instabug internal log
<p>
These logs are then sent along the next uploaded report.
All log messages are timestamped <br/>
Logs aren't cleared per single application run.
If you wish to reset the logs,
use [#clearLogs()](#clearLogs()) ()}
</p>
Note: logs passed to this method are <b>NOT</b> printed to Logcat

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| message | the message |

<a name="module_Instabug.clearLogs"></a>

### Instabug.clearLogs()
Clears Instabug internal log

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
<a name="module_Instabug.setUserAttribute"></a>

### Instabug.setUserAttribute(key, value)
Sets user attribute to overwrite it's value or create a new one if it doesn't exist.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  

| Param | Description |
| --- | --- |
| key | the attribute |
| value | the value |

<a name="module_Instabug.getUserAttribute"></a>

### Instabug.getUserAttribute(key, userAttributeCallback)
**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
**Summary**: Returns the user attribute associated with a given key.
 aKey  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | The attribute key as string |
| userAttributeCallback | <code>userAttributeCallback</code> | callback with argument as the desired user attribute value |

<a name="module_Instabug.removeUserAttribute"></a>

### Instabug.removeUserAttribute(key)
Removes user attribute if exists.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
**See**: #setUserAttribute(String, String)  

| Param | Description |
| --- | --- |
| key | the attribute key as string |

<a name="module_Instabug.getAllUserAttributes"></a>

### Instabug.getAllUserAttributes(userAttributesCallback)
**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
**Summary**: Returns all user attributes.  

| Param | Type | Description |
| --- | --- | --- |
| userAttributesCallback | <code>userAttributesCallback</code> | callback with argument A new dictionary containing all the currently set user attributes, or an empty dictionary if no user attributes have been set. |

<a name="module_Instabug.clearAllUserAttributes"></a>

### Instabug.clearAllUserAttributes()
Clears all user attributes if exists.

**Kind**: static method of <code>[Instabug](#module_Instabug)</code>  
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
| reportType | <code>reportType</code> | Type of report that has been sent. Will be set to IBGReportTypeBug in case the SDK has been dismissed without selecting a report type, so you might need to check issueState before reportType |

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

<a name="module_Instabug..userAttributeCallback"></a>

### Instabug~userAttributeCallback : <code>function</code>
return callback

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  

| Param | Type | Description |
| --- | --- | --- |
| value | <code>string</code> | for key in user attributes. |

<a name="module_Instabug..userAttributesCallback"></a>

### Instabug~userAttributesCallback : <code>function</code>
return callback

**Kind**: inner typedef of <code>[Instabug](#module_Instabug)</code>  
**Param{object}**: userAttributes Dictionary of the user attributes.  
