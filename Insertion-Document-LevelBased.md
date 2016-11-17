This document provides a standardizes how you should record events and parameters in a level based game. You are **_strongly advised_** to use standard events and corresponding syntax to record player behavior in your game.

## Format
The standard means of recording an event is by creating a dictionary and then calling the appropriate SendEvent function. The following is a C# example for sending an event with embedded custom data.
```cs
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);


//Event Dictionary containing three standard Gravitum Paramters and the embedded customData
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterLevel”,3);
eventData.Add("ParameterSubLevel”,”Roses”);
eventData.Add("ParameterScore”,10456);	
eventData.Add("CustomData",customData); //Add Custom data Dict

//Record the event
Gravitum.Analytics.SendEvent ("EventLevelFail", eventData);
```

# Pre-Defined Events
The rest of this document lists pre-defined documents in Gravitum for recording most player gameplay events.


**1.** Game Tutorial
------

a) **EventTutorialStarted** :  When the intro tutorial starts (if any)

C# Example:

```cs
{
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);   


//This event has no standard Gravitum Params. Only custom data if you choose to send any.
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("CustomData",customData); //Add Custom data Dict    

//Record the event
Gravitum.Analytics.SendEvent ("EventTutorialStarted", eventData);
} 

```

b) **EventTutorialSkipped** :  When the intro tutorial skipped (if any)
```cs
{
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);   


//This event has no standard Gravitum Params. Only custom data if you choose to send any.
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("CustomData",customData); //Add Custom data Dict    

//Record the event
Gravitum.Analytics.SendEvent ("EventTutorialSkipped", eventData);
} 

```


c) **EventTutorialComplete** : When the intro tutorial is finished

```cs
{
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);   


//This event has no standard Gravitum Params. Only custom data if you choose to send any.
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("CustomData",customData); //Add Custom data Dict    

//Record the event
Gravitum.Analytics.SendEvent ("EventTutorialComplete", eventData);
} 

```


**2.** Game Navigation
------

a) **EventScreenSelected** :  When the player navigates to a particular screen in the game.

```cs
{ 
   
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("numFailiures" : 1);
customData.Add ("Health" : 40);  
customData.Add("Shields" : 47); 


//This event has no standard Gravitum Params. Only custom data if you choose to send any.
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "ParameterScreenName" : "Screen 1");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventScreenSelected", eventData);

}

```

**3.** Game Play Progression
------

a) EventLevelStart: When a player starts a level.

```cs
{
    "event" : "EventLevelStart", 
    "ParameterLevel" : 1,"ParameterSubLevel" : 4,"ParameterScore" : 110,
    "CustomData" : {"numFailiures" : 1,"Health" : 98.5,"Shields" : 97.5}

}
```

b) EventLevelFinish: When a player finishes a level.

c) EventLevelFailed: When a player fails to finish a level.

d) EventAcheivement: When an achievement is unlocked while playing the game.

```cs
{ 
   
    "event" : "EventAchievement", 
    "ParameterAchievmentID" : "Special Axe", 
    "CustomData" : {"numLives" : 3,"Health" : 98.5,"Swords" : 2}
    
}

```

**4.** Vitual Currency
------

a) EventSpendVirtualCurrency : When Virtual Currency is spent in the game

```cs
{ 
   
    "event" : "EventSpendVirtualCurrency", 
    "ParameterValue" : 9.99, 
    "ParameterCurrency":"USD",
    "CustomData" : {"itemPurchased" :"GoldCoins","itemPurchaseQuantity" :200}
    
}

```

b) EventEarnVirtualCurrency : When a virtual currency is earned



**5.** Store
------

a) EventStoreSelect : Store is opened

b) EventStoreItemSelect : When the user selects an item in the Store

```cs

{
    "event" : "EventStoreItemSelect", 
    "ParameterItemName" : 9.99, 
    "CustomData" : {"itemStoreSelected" :"Gems","itemStorePurchaseSelected" :10000}

}
```







**6.** Social
------

a) SocialLogin: When the player logs in

b) SocialShare: When the player shares game play info

```cs
{ 
   
    "event" : "SocialShare", 
    "ParameterSocialNetwork" : "Facebook", 
    "CustomData" : {"SocialShareEvent" :"LevelUnlock"}
    
}

```

c) SocialLogout : When the player logs out


