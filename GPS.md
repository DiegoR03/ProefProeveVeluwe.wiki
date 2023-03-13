## GPS

The GPS data gets updated from one GPS script and other scripts that need the devices current GPS data can 

<img src=https://user-images.githubusercontent.com/55579218/224684828-d39f4c5a-4ab1-4601-892b-773c31cd57b4.png width= 40% height = auto>


## GPS Debug Window 

The GPS debug Window is made to help development. Via the debug window we can see the device's current location. The debug script takes the current GPS values from the GPS getter script and makes that data visible trough a simple UI window.

```Cs
        private void UpdateDebugWindow()
        {
            //Access granted to GPS values and it has been initialized
            GPSStatus.text = "Running";

            latitudeValue.text = _GPSData.CurrentLatitude.ToString();
            longitudeValue.text = _GPSData.CurrentLongitude.ToString(); 
            altitudeValue.text = _GPSData.CurrentAltitude.ToString();
            horizontalAccuracyValue.text = _GPSData.HorizontalAccuracy.ToString();
            timeStampValue.text = _GPSData.TimeStamp.ToString();
        }
```

## Coordinate Checker

The coordinate checker calculates the distance between the current longitude and latitude of the current device to the longitude and latitude of a list of waypoints with the haversine formula.

<img src=https://user-images.githubusercontent.com/55579218/224704790-e30880ed-8fa7-4c82-bf5c-fa818b06b75e.png width= 40% height = auto>

