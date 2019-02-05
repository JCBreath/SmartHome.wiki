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
From [CNBlog](https://www.cnblogs.com/koala0521/p/7845968.html)

#### Add Chinese messages