Welcome to the GPS-Python wiki!

INITIAL COMMIT:
You can find 4 functions:
	- signal_handler(_signal, _frame)
	- readGPS(_connection)
		Read a single GPGGA frame and return it
	- initSerialGPS()
		Open the serial port you connected the GPS to.
	- run_as_main()
and 1 Class:
	- TrameGPGGA
		Methods
			- format()
				Return a formatted string to display into your terminal (or whatever you want)
		Properties
			- self.time = {'H':time[:2], 'M':time[2:4], 'S':time[4:6]}
			- self.latitude = latitude
			- self.lat_Cardinal = lat_Cardinal
			- self.longitude = longitude
			- self.long_Cardinal = long_Cardinal
			- self.quality = quality
			- self.satellites = satellites
			- self.precision = precision
			- self.altitude = altitude

TODO:
- Make a dynamic serial port selecter
- read other types of frames