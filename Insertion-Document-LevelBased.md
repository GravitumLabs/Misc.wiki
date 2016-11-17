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


//Event Data with the standard ParameterScreenName as the the event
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

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("numFailiures" : 1);
customData.Add ("Health" : 40);  
customData.Add("Shields" : 47); 


//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "ParameterLevel" : 2);
eventData.Add("ParameterSubLevel" : 4);
eventData.Add("ParameterScore" : 110);

eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventLevelStart", eventData);

}

```

b) EventLevelFinish: When a player finishes a level.

```cs

{ 

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("numFailiures" : 1);
customData.Add ("Health" : 40);  
customData.Add("Shields" : 47); 


//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "ParameterLevel" : 3);
eventData.Add("ParameterSubLevel" : 2);
eventData.Add("ParameterScore" : 230);

eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventLevelFinish", eventData);

}

```

c) EventLevelFailed: When a player fails to finish a level.

```cs

{ 

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("numFailiures" : 1);
customData.Add ("Health" : 40);  
customData.Add("Shields" : 47); 


//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "ParameterLevel" : 2);
eventData.Add("ParameterSubLevel" : 4);
eventData.Add("ParameterScore" : 110);

eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventLevelFailed", eventData);

}

```

d) EventAcheivement: When an achievement is unlocked while playing the game.

```cs
{ 
  
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);   

//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterAchievmentID" : "Special Axe");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventAchievement", eventData);

}

```

**4.** Virtual Currency
------

a) EventSpendVirtualCurrency : When Virtual Currency is spent in the game

```cs
{ 
   

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("itemPurchased" :"GoldCoins");
customData.Add ("itemPurchaseQuantity" :200);  



//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "ParameterValue" : 9.99);
eventData.Add("ParameterCurrency":"USD");


eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventSpendVirtualCurrency" : eventData);


}

```

b) EventEarnVirtualCurrency : When a virtual currency is earned


```cs
{ 
   

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);



//Event Data with different standard events
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add( "itemEarnt" :"Gems");
eventData.Add("itemEarntQuantity" :20);

eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventEarnVirtualCurrency" : eventData);

}

```


**5.** Store
------

a) EventStoreSelect : Store is opened

```cs

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);   


//This event has no standard Gravitum Params. Only custom data if you choose to send any.
Dictionary<string, object> eventData = new Dictionary<string, object> ();

eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventStoreSelect" : eventData);

```

b) EventStoreItemSelect : When the user selects an item in the Store

```cs

{
 
//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("itemStoreSelected" :"Gems");
customData.Add ("itemStorePurchaseSelected" :10000);   


//This event has 1 standard Gravitum Params
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterItemName" : "10k Pack");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("EventStoreSelect" : eventData);



}
```

**6.** Social
------

a) SocialLogin: When the player logs in

```cs

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);    


//This event has 1 standard Gravitum Params
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterSocialNetwork" : "Facebook");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("SocialLogin" : eventData);


```

b) SocialShare: When the player shares game play info

```cs
{ 
   //Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("SocialShareEvent" :"LevelUnlock");
 

//This event has 1 standard Gravitum Params
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterSocialNetwork" : "Facebook");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("SocialShare" : eventData);

  
}

```

c) SocialLogout : When the player logs out

```cs

//Create a Dictionary to hold your custom data
Dictionary<string, object> customData = new Dictionary<string, object> ();
customData.Add ("custom_string_data", "string_data");
customData.Add ("custom_int_data", 10101);    


//This event has 1 standard Gravitum Params
Dictionary<string, object> eventData = new Dictionary<string, object> ();
eventData.Add("ParameterSocialNetwork" : "Facebook");
eventData.Add("CustomData",customData); //Add Custom data Dict 

//Record the event
Gravitum.Analytics.SendEvent ("SocialLogout" : eventData);


```


