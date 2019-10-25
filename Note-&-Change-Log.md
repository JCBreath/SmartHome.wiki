### 8/13/2019
#### Added wall-mount switch control and editing functions
```js
rs485.Start(OnData);
```
```js
var _switch = data.switches[switch_id];
var _switch_case = _switch.cases[switch_case];
var action_type = _switch_case.code.substring(0, 1);		
if(action_type == 'D') {
	var action_code = _switch_case.code.substring(1, 7);
	if(action_code.substring(4, 6)) {
		SwitchDevice(action_code.substring(0, 4), action_code.substring(4, 6));
	} else {
		ToggleDevice(action_code.substring(0, 4));
	}
} else if(action_type == 'S') {}
```
### 8/10/2019
#### Test successful
* The smart home system and the redirect service are alive for the whole test
### 8/1/2019
#### A 10-day tour - the first reliability test
* Garden watering and monitoring devices installed and added to the system
* Redirect service implemented and started on a public server
### 7/18/2019
#### Reorganized [modules](https://github.com/JCBreath/SmartHome/tree/master/modules)
* Now modules are packed in seperate files
### 7/10/2019
#### Basic device control
* Full list of available devices  
* Basic toggle button style
* Simple toggle commands
* Change most English words to Chinese for my parents
#### Keep [XLSX](https://github.com/JCBreath/SmartHome/blob/master/modules/xlsx.js) loading & saving function
```js
var xlsx = require("./modules/xlsx");
```
#### Additional [MangoDB](https://github.com/JCBreath/SmartHome/blob/master/modules/mongo.js), JSON options
```js
var mongo = require("./modules/mongo");
```

### 2/9/2019
#### Get the DisplayMember text of the selected item
```c#
roomList.GetItemText(roomList.SelectedItem)
```

#### Bind ListBox/ComboBox/DataGridView with database
```c#
SQLiteDataAdapter deviceDBAdapter = new SQLiteDataAdapter("SELECT * FROM DEVICE_TABLE", dbConnection);
DataTable deviceDT = new DataTable();
deviceDBAdapter.Fill(deviceDT);
deviceDataGridView.DataSource = deviceDT;
```

### 2/8/2019

#### Room database structure
|Room ID|Room Name|Level|
|------|------|------|
|101|Living Room|1|
|201|Bedroom|2|

#### Device database structure

| Device ID | Device Name | Device Category | Device Address | Room ID (or Room Name) |
| ------ | ------ | ------ | ------ | ------ |  
| 1010101   | Main Light  | Smart Light (01)| 1A11012390     | 101                    |  
| 1010301   | Main AC     | AC (03)         | 2C00117640     | 101                    |  

#### Operation database structure (AutoGen)

|Operation ID|Operation Name|Code|
|------|------|------|
|101010100|On|1A110123900100010F|
|101010100|Off|1A110123900000010F|

#### Room ID Rule
||Level Number|Room Number|
|------|------|------|
|Digit|1|2|
|Example|1|01|
|Explain|Level 1|Room #1|

#### Device ID Rule
||Room ID|Category ID|Device Number|
|------|------|------|------|
|Digit|3|2|2|
|Example|101|01|01|

#### SQLite3 in VS

In NuGet, search SQLite

### 2/7/2019

#### Crawler referer in request headers
Resolve rejections from the server
```js
var options = {
	hostname: 'd1.weather.com.cn',
	port: 80,
	path: '/weather_index/101210401.html?_=1549535812225',
	//path: '/dingzhi/101210401.html?_=1549535812176',
	method: 'GET',
	headers: {
		'Accept-Encoding':'utf-8',
		'Referer':'http://www.weather.com.cn/'
	}
}
```

#### Crawler request encoding
Resolve stream encoding from raw hex buffer to UTF-8
```js
var req = http.get(options, function(res) {
	res.setEncoding("utf-8");
	res.on('data', function(chunk) {
		console.log(chunk);
	});
});
```




### 2/5/2019
#### Local jquery file in `index.html`
```js
<script type="text/javascript" src="./js/jquery.min.js"></script>
```

#### Get IP in `TestServer.js`
```js
function getIPAdress(){
    var interfaces = require('os').networkInterfaces();
    for(var devName in interfaces){
        var iface = interfaces[devName];
        for(var i=0;i<iface.length;i++){
            var alias = iface[i];
            if(alias.family === 'IPv4' && alias.address !== '127.0.0.1' && !alias.internal){
                return alias.address;
            }
        }
    }
}
```
From [CNBlog](https://www.cnblogs.com/cymhappy/p/4560901.html)

#### Add Chinese messages


### Previous log has been stored on OneNote.