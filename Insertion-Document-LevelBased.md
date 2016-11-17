### **Events Insertion Document**

This document provides a standardised document to insert events in a level based game.


**1.** Game Tutorial
------

a) **EventTutorialStarted** :  When the intro tutorial starts (if any)

C# Example:

```ruby
{ 
    //Custom Data Dict
  Dictionary<string, object> customData = new Dictionary<string, object> ();
  customData.Add("TutorialType","IntroGame");
  Gravitum.Analytics.SendEvent ("EventTutorialStarted", customData);
} 

```

b) **EventTutorialSkipped** :  When the intro tutorial skipped (if any)

c) **EventTutorialComplete** : When the intro tutorial is finished


**2.** Game Navigation
------

a) **EventScreenSelected** :  When the user selects a certain screen on the game screen.

```ruby
{ 
   
    "event" : "EventScreenSelected", 
    "data" : {
        "ParameterScreenName" : "TheJungle", 
        "ParameterLevel" : NumberInt(1)
    }
}

```

**2.** Game Play Progression
------

a) EventLevelStart: When a player starts a level.

```ruby
    "event" : "EventLevelStart", 
    "data" : {
        "Action" : "Start", 
        "Level" : NumberInt(16)
```

b) EventLevelFinish: When a player finishes a level.

c) EventLevelFailed: When a player fails to finish a level.

d) EventAcheivement: When an achievement is unlocked while playing the game.

```ruby
{ 
   
    "event" : "EventAchievement", 
    "data" : {
        "ParameterAchievmentID" : "Special Axe", 
        "ParameterLevel" : NumberInt(1)
    }
}

```


