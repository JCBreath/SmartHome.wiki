### 2/8/2019
#### Device database structure

| Device ID | Device Name | Device Category | Device Address | Room ID (or Room Name) |
| ------ | ------ | ------ | ------ | ------ |  
| 1010101   | Main Light  | Smart Light (01)| 1A11012390     | 101                    |  
| 1010301   | Main AC     | AC (03)         | 2C00117640     | 101                    |  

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