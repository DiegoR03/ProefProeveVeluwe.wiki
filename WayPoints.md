# WayPoints

Binnen Unity hebben wij ervoor gezorg dat je waypoint makkelijk kan toevoegen en aanmaken. Door gebruik te maken van ```Scriptable Objects``` kunnen wij objects aanmaken met andere values die dezelfde functies hebben. Op deze manier kunnen wij als developers makkelijke de coordinated van waypoint invoeren zonder dat wij die slordig in de code zetten.<br/>

Dit is de code die wij gebruiken om deze waypoint objects aan te maken.
```cs
[CreateAssetMenu(fileName = "GPSWayPointsData", menuName = "GPSWayPointsData", order = 1)]
public class GPSWayPointsData : ScriptableObject
{
    [SerializeField, Tooltip("Retrieves the name of the waypoint")] private string waypointName;
    [SerializeField, Tooltip("Get the longitude value of the location within the GPS")] private Double longitudeValue;
    [SerializeField, Tooltip("Gets the latitude value of the location within the GPS")] private Double latitudeValue;

    //The data for the waypoints
    public string WaypointName => waypointName;
    public Double LongitudeValue => longitudeValue;
    public Double LatitudeValue => latitudeValue;
}
```

Zoals je ziet gebruiken wij drie verschillende values; `WaypointName`, `LongitudeValue` en `LatitudeValue`. Deze values gebruiken wij om 'real-life' data om te zetten in Unity data.<br/>

<img src="https://user-images.githubusercontent.com/54799111/224552192-eff3435f-db76-4805-9e82-4b5937f4a239.png" width=45% height=auto><br/>

* WaypointName = Is de naam van de waypoint, op deze manier kunnen wij de waypoint beter onderscheiden. <br/>
* LongitudeValue= Is de longitude coordinate value die wij gebruiken van de echte wereld. <br/>
* LatitudeValue= Is de latitude coordinate value die wij gebruiken van de echte wereld.
<br/>

Nadat wij deze waypoint hebben aangemaakt zetten we deze in een lijst, op deze manier kunnen wij een 'route' vormen met de waypoint naar onze keuze. Dit doen wij in de ```GPSRoutes``` script.<br/>

<img src="https://user-images.githubusercontent.com/54799111/225322322-e0d26b77-dfc8-4526-8d1c-974b3cd11244.png" width=45% height=auto><br/>

Dit is de code die wij gebruiken om alle waypoints in een lijst te zetten.
```Cs
[CreateAssetMenu(fileName = "GPSRoutes", menuName = "GPSRoute", order = 1)]
public class GPSRoutes : ScriptableObject
{
    [SerializeField] private GPSWayPointsData[] wayPoints;

    //retrieves all the waypoint put in a List
    public GPSWayPointsData[] GetAllWayPoints()
    {
        return wayPoints;
    }
}
```
Deze lijst is aanpasbaar, dus je kan elke sequence aan waypoints hier in plaatsen in elke volgorde.

<img src= "https://user-images.githubusercontent.com/54799111/224552406-6c1885d9-8c3c-4bed-a6e0-1e9a48784d60.png" width=45% height=auto>


