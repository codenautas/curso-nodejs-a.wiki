https://apps.twitter.com/

https://dev.twitter.com/streaming/reference/post/statuses/filter

https://www.npmjs.com/package/node-tweet-stream

https://github.com/kcbanner/connect-mongo

```javascript
"use strict";

var express =require("express");
var app = express();

const session = require('express-session');
const MongoStore = require('connect-mongo')(session);

//La session es un middleware
app.use(session({
    secret: 'anitalavalatina',
    store: new MongoStore({
        url:"mongodb://localhost:27017/gcba",
        ttl: 60 //60 Segundos
    })
}));

app.get("/visitas",function(req,res){
    res.json(req.session.count);
});

app.get("/login",function(req,res){
    if( req.session ){
        if(req.session.count){
            req.session.count++;
        }else{
            req.session.count = 1;
        }
    }
    res.send("/login");
});


app.listen(3000,function(){
    console.log("Server up");
});
```


Para Encriptar
```javascript
"use strict";
const crypto = require("crypto");
module.exports = {
    encrypt: (toEncrypt) => crypto.createHash("sha1").update(toEncrypt).digest("hex")
};
```

```javascript
var utils = require("./lib/utils");
var unaPassEnctryptada = utils.encrypt("password");
```

La lib para crear una session de express y mongo
https://github.com/kcbanner/connect-mongo
