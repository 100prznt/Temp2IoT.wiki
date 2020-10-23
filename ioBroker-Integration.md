## Objects
Define a new device (e.g. "Temp2IoT") under userdata with one state for the temperature measvalue.

### Sample
Device and state tree (sample screenshot from another project):
![ioBroker objects](https://raw.githubusercontent.com/100prznt/EzoGateway/master/docu/ioBrokerImplementation/objects.png)


State settings:
![ioBroker objects](https://raw.githubusercontent.com/100prznt/EzoGateway/master/docu/ioBrokerImplementation/state_detail.png)
 Set the type to `numeric` and add a `unit` attribute if needed.

## Script
Create a new script:
```
const url = 'http://<Temp2IoT IP>/api';
const idTemp = '0_userdata.0.Temp2IoT.Temperatur';
 

schedule('* * * * *', function() { //every minute
    request(url, function(error, response, result) {
        let obj = JSON.parse(result);
        setState(idTemp,  parseFloat(obj.temperature), true);
    });
});
```