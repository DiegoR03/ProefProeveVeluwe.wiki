## GPS



## GPS Debug Window 

The GPS debug Window is made to help development. Via the debug window we can see if longitude and latitude input values stay accurate and we can tweak them when they do not match anymore. It also sets up a good starting point for our project.

```Cs
private void UpdateGPSData()
{
    //Returns the current Longitude and Latitude value of the device the application runs 
    _currentLatitude = Input.location.lastData.latitude;
    _currentLongitude = Input.location.lastData.longitude;
};
```

