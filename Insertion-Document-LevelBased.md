### **Events Insertion Document**

This document provides a standardised document to insert events in a level based game.


**1.** Game Tutorial
------

a) **EventTutorialStarted** :  When the intro tutorial starts (if any)

JSON Example:
```ruby
{ 
    "_id" : ObjectId("578e6d72b34b99040249f36c"), 
    "user" : ObjectId("578e53a0b34b990401673bb6"), 
    "session" : ObjectId("578e6d5eb34b99040249f36b"), 
    "event" : "EventTutorialStarted", 
    "project" : NumberInt(4), 
    "platform" : NumberInt(2), 
    "created_ts" : NumberInt(1468951922), 
    
}
```

b) **EventTutorialSkipped** :  When the intro tutorial skipped (if any)

c) **EventTutorialComplete** : When the intro tutorial is finished


**2.** Game Navigation
------

a) **EventScreenSelected** :  When the user selects a certain screen on the game screen.

```ruby
{ 
    "_id" : ObjectId("578e75acb34b990401673bc3"), 
    "user" : ObjectId("578e53a0b34b990401673bb6"), 
    "session" : ObjectId("578e758ab34b99040249f36e"), 
    "event" : "EventScreenSelected", 
    "project" : NumberInt(4), 
    "platform" : NumberInt(2), 
    "created_ts" : NumberInt(1468954028), 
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

```

b) EventLevelFinish: When a player finishes a level.

c) EventLevelFailed: When a player fails to finish a level.

d) EventAcheivement: When an achievement is unlocked while playing the game.


