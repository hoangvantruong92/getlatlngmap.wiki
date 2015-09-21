<!DOCTYPE html>
<html>
  <head>
    <title>Geocoding service</title>
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no">
    <meta charset="utf-8">
    <style>
      html, body {
        height: 100%;
        margin: 0;
        padding: 0;
      }
    
    </style>
  </head>
  <body onload="initMap()">
 <script></script>
    Latitude: <input type="text" id ="lat" class="form-control"  name="seller[latitude]"  />
	Longlatude: <input type="text" id= "lng" class="form-control"  name="seller[longitude]"  />		
	<p class="ms-note"><?php echo $ms_account_sellerinfo_latlng_note; ?></p>
	<input id="address" type="textbox" value="Sao đỏ, chí linh" >
      <input id="submit" type="button" value="Tìm kiếm">				
<div id="map" style="height: 400px; width:400px"></div>
<script>
function initMap() {
	
  var map = new google.maps.Map(document.getElementById('map'), {
    zoom: 5,
    center: {lat: 21.1123, lng: 106.3919}
  });
  var geocoder = new google.maps.Geocoder();
	
  document.getElementById('submit').addEventListener('click', function() {
    geocodeAddress(geocoder, map);
  });
}
function geocodeAddress(geocoder, resultsMap) {
  var address = document.getElementById('address').value;
  geocoder.geocode({'address': address}, function(results, status) {
    if (status === google.maps.GeocoderStatus.OK) {
      resultsMap.setCenter(results[0].geometry.location);
	  resultsMap.setZoom(15);
      var marker = new google.maps.Marker({
        map: resultsMap,
		draggable: true,
		animation: google.maps.Animation.DROP,
		position: results[0].geometry.location
      });
// nghe sự kiện	
marker.addListener('dragend', function() {
	var pos = marker.getPosition();
	var lat = pos.lat().toFixed(4);
	var lng = pos.lng().toFixed(4);
	document.getElementById('lat').value=lat;
	document.getElementById('lng').value=lng;

	});
	
    } else {
      alert('Lỗi không tìm thấy địa điểm: ' + status);
    }
  });
}


</script>
<script type="text/javascript" src="http://maps.googleapis.com/maps/api/js?key=#YOUR-GOOGLE-API-KEY#&sensor=false"></script>
  </body>
</html>