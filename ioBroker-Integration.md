## Objects
Define a new device (e.g. "Temp2IoT") under userdata with one state for the temperature measvalue.

### Sample
Device and state tree:
![ioBroker objects](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/iobroker_objects.png)


State settings:
![ioBroker objects](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/iobroker_object.png)
Set the type to `numeric` and add a `unit` attribute if needed.

## Script
Create a new script:
```
const url = 'http://<Temp2IoT IP>/api';
const idTemp1 = '0_userdata.0.Temp2IoT.Temperatur_Water';
const idTemp2 = '0_userdata.0.Temp2IoT.Temperatur_Ambi';
 

schedule('* * * * *', function() { //every minute
    request(url, function(error, response, result) {
        let obj = JSON.parse(result);
        setState(idTemp1,  parseFloat(obj.sensors['0'].value), true);
        setState(idTemp2,  parseFloat(obj.sensors['1'].value), true);
    });
});
```

## Script with axios.get():
```
const axios = require('axios');

const url = 'http://<Temp2IoT IP>/api';
const idTemp1 = '0_userdata.0.Temp2IoT.Temperatur_Water';
const idTemp2 = '0_userdata.0.Temp2IoT.Temperatur_Ambi';
 

schedule('* * * * *', async function() { //every minute
    try
    {
        let response = await axios.get(url);
        let obj = response.data;
        setState(idTemp1,  parseFloat(obj.sensors['0'].Value), true);
        setState(idTemp2,  parseFloat(obj.sensors['1'].Value), true);
    }
    catch (error)
    {
        log(exMsg, 'error');
    }
});
```

### Sample view in ioBroker
![ioBroker objects](https://raw.githubusercontent.com/100prznt/Temp2IoT/master/docu/iobroker_script.png)