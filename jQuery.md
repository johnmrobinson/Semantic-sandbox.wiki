# jQuery

This is the place to start.

## References

* [Javascript and JQuery complete video course]() available on O'Reaily Safari
* [jQuery in action](). Yehuda Katz.
* [learn.jquery.com](http://learn.jquery.com)

## Use

### AJAX

```
$.ajax({url: "", crossDomain: true, success: "handlerFunction"})
```

Note that function can be an anonymous function. Full example: 

```
// http://timezonedb.com/api
function getTime() {
	$.ajax({
		url:"http://api.timezonedb.com/", 
		crossDomain: true,
		data: {
			zone: "America/Toronto",
			format: "json",
			key: "ME34O8OWG3B9"
			},
		cache: false,
		success: function(obj) { 	
			$("#timeInput").val(obj.timestamp);
			# here we are using val() as a setter.
		}	
	})
}
```


To get a string right use

```
escape()
```


## jQuery in action (3rd ed.)

* [Source code](https://github.com/AurelioDeRosa/jquery-in-action)
