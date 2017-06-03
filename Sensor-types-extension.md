All the sensor types are saved in the database. To add or change a sensor type that should be supported from the first run, the insertStaticSensorType function in sensorDatDbHelper class needs to be modified.

```Java
typeList.add(new SensorType("temperature", "°C", true, true, new SensorLimits(-15.0, 10.0, 30.0)));
typeList.add(new SensorType("humidity", "%RH", true, true, new SensorLimits(20, 40, 65)));
typeList.add(new SensorType("pressure", "hPa", true, true, new SensorLimits(700, 850, 1050)));
```
Figure 1

Figure 1 shows how start sensor types can be created. Adding a Sensor Type object in the typeList list in the insertStaticSensorType function will result in the sensor type being added. Removing sensor types here will make the application unaware of the type. The sensor type objects are created with the name of the sensor type, followed by the unit and then the two flags of supported and active. Of the two flags the first decide whether the application should save incoming data and the second if the sensor type should be listed for the user as an alternative in the list and map view. The last field when creating a Sensor Type object is the limit. Limits decide how the different values will be represented on the map view, where depending on whether it is over or under one it will give different colors to the marker. If you don’t have any limits these three values can be put to zero.
