In here, we'll create marker on a google maps where the latitude and longtitude located in database.
This is the ouput that we create as shown by figure.1 below:

![marker google maps](https://2.bp.blogspot.com/-RvzC8OCoCgw/VyuWJQtTkVI/AAAAAAAACCw/AV6DIH2UDz0W4wm2SA1zPyxQMh6NJITowCKgB/s640/output_multimarker.png)

Firstly, we prepare a database to store the data. Here is the script database:


       `CREATE TABLE IF NOT EXISTS `data_location` (
        `id` int(11) NOT NULL AUTO_INCREMENT,
        `desc` varchar(255) NOT NULL,
        `lat` float(10,6) NOT NULL,
        `lon` float(10,6) NOT NULL,
         PRIMARY KEY (`id`)
        ) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=6 ;

        INSERT INTO `data_location` (`id`, `desc`, `lat`, `lon`) VALUES
        (1, 'Ibukota Provinsi Aceh', 5.550176, 95.319260),
        (2, 'Ibukota Kab.Aceh Jaya', 4.727890, 95.601372),
        (3, 'Ibukota Abdya', 3.818570, 96.831841),
        (4, 'Ibukota Kotamadya Langsa', 4.476020, 97.952446),
        (5, 'Ibukota Kotamadya Sabang', 5.909284, 95.304741);`

Then create file php connection,example:

       `<?php
        $con=mysqli_connect("localhost","root","","googlemap");
       ?>`

Call server google Maps in your site by setting sensor=false, because we'll give certain location

      `<script src="http://maps.google.com/maps/api/js?sensor=false"></script>`

Next step we create variabel infoWindow,mapOptions, create map and variabel bounds

      `// Variabel untuk menyimpan informasi (desc)
      var infoWindow = new google.maps.InfoWindow;

      //  Variabel untuk menyimpan peta Roadmap
      var mapOptions = {
      mapTypeId: google.maps.MapTypeId.ROADMAP
      } 

      // Pembuatan petanya
      var map = new google.maps.Map(document.getElementById('map-canvas'), mapOptions);
      
      // Variabel untuk menyimpan batas kordinat
      var bounds = new google.maps.LatLngBounds();`

See More in : [Marker Google Maps From Database](http://ilmu-detil.blogspot.co.id/2016/05/php-marker-google-maps-dari-database.html)