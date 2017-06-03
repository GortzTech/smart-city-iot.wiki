```java
dataStructures.add(new DataStructure("senML","broker"));
```
Figure 7, adding a new data structure suitable for a broker system
 
To separate data structures belonging to API connections and broker connections, they are added with the name and the connection’s group name (seen in figure 7). The senML data structure is only used for broker connections and thus associated with the connection group "broker". Other data structures such as "gortz" are only used for API connections and thus associated with the connection group "api". In addition to adding the data structure as an alternative in the database and creating an object to get the right endpoints from, the actual convertion will need to be implemented.

```
switch (dataType){
  ...
   case "senML":
 
           JSONArray arr = new JSONArray(message);
           JSONObject node = arr.getJSONObject(0);
           sensorNodeBaseMessage.setId(node.getString("bn"));
           Date timestamp = null;
           if(node.has("bt")) {
               timestamp = new Date(node.getLong("bt"));
           }
           ...
 
           for (int i = 1; i < arr.length(); i++) {
               JSONObject sensor = arr.getJSONObject(i);
               String SenMLsensorType = (String) sensor.get("n");
               SenMLsensorType = SenMLsensorType.substring(SenMLsensorType.lastIndexOf(";") + 1, SenMLsensorType.length());
               double sensorValue = Double.valueOf(String.valueOf(sensor.get("v")));
 
               if(!sensorData.containsKey(SenMLsensorType)) sensorData.put(SenMLsensorType,new ArrayList<SensorValue>());
 
               if(timestamp != null){
                   sensorData.get(SenMLsensorType).add(new SensorValue(timestamp,sensorValue));
               }else{
                   sensorData.get(SenMLsensorType).add(new SensorValue(sensorValue));
               }
           }
       break;
   default:
       Log.e(TAG, "Not a supported data type " + dataType);
       break;
}
```
Figure 8, converting from senML to the SensorNodeBaseMessage class
 
A convertion that will take the format and retrieve all the necessary parts of the response message and put them in the SensorNodeBaseMessage class that the program uses. In figure 8 an example can be seen where we retrieve all the necessary information from the SenML structure. 
