在页面加载时候运行一次，确保执行js之前页面所有的dom已经准备就绪。


#### json
```
$.getJSON("/json/cats.json", function(json) {
  $(".message").html(JSON.stringify(json));
});
```
```
json.forEach(function(val) {
  var keys = Object.keys(val);
  keys.forEach(function(key) {
    key + ": " + val[key]
  });
});
```
json = json.filter(function(val) {
  return (val.id !== 1);
});


通过浏览器navigator获得我们当前所在的位置geolocation。

位置的信息包括经度longitude和纬度latitude。
```
if (navigator.geolocation) {
  navigator.geolocation.getCurrentPosition(function(position) {
    $("#data").html("latitude: " + position.coords.latitude + "<br>longitude: " + position.coords.longitude);
  });
}
```
