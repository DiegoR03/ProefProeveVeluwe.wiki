# PushNotifications

Via de Mobile Notifications package kunnen wij notificaties door sturen naar de gebruikers mobiel. Door gebruik te maken van de ```AndroidNotificationChannel``` Struct kan de gebruiker zelf aan of uit zetten welke notificaties ze binnen krijgen en wij notificaties kunnen sorteren. Via de ```AndroidNotificationCenter.RegisterNotificationChannel(AndroidNotificationChannel channel)``` functie wodrt deze kanaal toegevoegd aan de telefoon.

```cs
var DistanceNotificationChannel = new AndroidNotificationChannel
{
    Id = DistanceNotication,
    Name = "Afstand Notficatie",
    Description = "Dit geeft je een notificatie waarneer je in de buurt bent van een spelletje",
    Importance = Importance.High
};

AndroidNotificationCenter.RegisterNotificationChannel(DistanceNotificationChannel);
```
^^^This is the creationg of a notification channel^^^

Specificaties voor de ```AndroidNotificationChannel``` Struct <br />
ID = Hiermee kunnen wij aangeven via welke kanaal de notificatie doorgestuurd moet worden. <br />
Name = Is de naam die in de telefoon getoond wordt van de notificatie kanaal. <br />
Description = Is de uitleg die in de notificatie kanaal heeft. <br />
Importance = is hoe belangrijk de notificatie is (dit zullen we meestal op High moeten zetten want anders komt die niet tevoorschijn op het scherm).

![image](https://user-images.githubusercontent.com/51416880/219605429-02234cdf-9b28-4b8e-b6ba-526077e45475.png)

Via de AndroidNotification struct kunnen wij een notificatie in elkaar zetten en doorsturen via de ```AndroidNotificationCenter.SendNotification(AndroidNotification notification, string channelId)``` function.

```Cs
var ClostToWaypointNotification = new AndroidNotification
{
    Title = "Veluwe Picknic",
    Text = "Je bent nu dichtbij een minigame",
    SmallIcon = "icon_0",
    LargeIcon = "icon_1",
};

AndroidNotificationCenter.SendNotification(ClostToWaypointNotification, DistanceNotication);
```
^^^This is the creation of a notification^^^

Specificaties voor de ```AndroidNotification``` Struct <br />
Title = Dit is de text boven aan het bericht in dikkegedrukte text. <br />
Text = Dit is het echte bericht onder de titel. <br />
SmallIcon = De small icon is de icon naast de notificatie om aan te geven welke app dit stuurt. <br />
LargeIcon = De large icon heeft dezelfde functie als de small maar voor de situatie waarbij de icoon meer zichtbaar is.

![image](https://user-images.githubusercontent.com/51416880/219605429-02234cdf-9b28-4b8e-b6ba-526077e45475.png)


