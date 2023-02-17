# PushNotifications

Via de Mobile Notifications package kunnen wij notificaties door sturen naar de gebruikers mobiel. Door gebruik te maken van de AndroidNotificationChannel Struct kan de gebruiker zelf aan of uit zetten welke notificaties ze binnen krijgen en wij notificaties kunnen soorteren. Via de AndroidNotificationCenter.RegisterNotificationChannel() functie kunnen wij deze kanaal toevoegen aan de telefoon.

<img width="594" alt="image" src="https://user-images.githubusercontent.com/51416880/219604885-1dc33906-c7f5-4ffa-98ad-4e22bc47ecdd.png">

Specificaties voor de AndroidNotificationChannel Struct <br />
ID = hiermee kunnen wij aangeven via welke channel de notificatie doorgestuurd moet worden <br />
Name = Is de naam die in de telefoon getoond wordt van de notificatie kanaal <br />
Description = Is de uitleg die in de notificatie kanaal heeft <br />
Importance = is hoe belangrijk de notificatie is (dit zullen we meestal op High moeten zetten want anders komt die niet tevoorschijn op het scherm)

![image](https://user-images.githubusercontent.com/51416880/219605429-02234cdf-9b28-4b8e-b6ba-526077e45475.png)


