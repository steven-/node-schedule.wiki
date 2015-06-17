The cron format consists of:
```
*    *    *    *    *    *
┬    ┬    ┬    ┬    ┬    ┬
│    │    │    │    │    |
│    │    │    │    │    └ day of week (0 - 7) (0 or 7 is Sun)
│    │    │    │    └───── month (1 - 12)
│    │    │    └────────── day of month (1 - 31)
│    │    └─────────────── hour (0 - 23)
│    └──────────────────── minute (0 - 59)
└───────────────────────── second (0 - 59, OPTIONAL)
```

Examples with the cron format:

```js
var schedule = require('node-schedule');

var j = schedule.scheduleJob('42 * * * *', function(){
	console.log('The answer to life, the universe, and everything!');
});
```

And:

```js
var j = schedule.scheduleJob('0 17 ? * 0,4-6', function(){
	console.log('Today is recognized by Rebecca Black!');
});
```

### Unsupported Cron Features

Currently, `W` (nearest weekday), `L` (last day of month/week), and `#` (nth weekday of the month) are not supported. Most other features supported by popular cron implementations should work just fine.

[cron-parser](https://github.com/harrisiirak/cron-parser) is used to parse crontab instructions.