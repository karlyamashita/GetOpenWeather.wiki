Welcome to the GetOpenWeather wiki!

# Description
This is an Arduino project based of the **ESP-8266** and **ESP-01S** WiFi module. The project is built in Visual Studio using Visual Micro plugin. If you prefer to compile and upload using the Arduino IDE you can just use the GetOpenWeather.ino file.

The code will allow the module to connect to the internet and grab weather information from openweathermap.org server. You will need to register for a new account and create an API key from openweathermap.org website. 

The code was written in **Visual Studio Code**. If you want to use the **Arduino Studio**, just open the **ino** sketch file.

# Commands
Using a serial program like Docklight or putty, you can send string commands with arguments to update the Wireless router credentials, API key, Zipcode and time offset.

The string commands to send to ESP
| Command  | Description |
| ------------- | ------------- |
| set ssid= | Send with ssid of Wi-Firouter in quotes. e.g. set ssid=myssid |
| set password= |  Send with password of Wi-Fi router in quotes. e.g. set password=mypassword |
| set api= |  Send with Open Weather Map API key. e.g. set api=xxxxxxxxxxxxxxxxxxx |
| set reset | Resets the ESP module |
| set clear settings |  Clears the ssid and password of router credentials from the ESP |
| get json text | gets the raw data from openweathermap.org server |
| get weather info |  Gets the weather from openweathermap.org server |
| set zipcode= |  Set the zipcode for openweathermap.org to get info from that location. |
| set ntp offset= |  Send with time offset in quotes. e.g. set ntp offset="-25200" |
| get ntp time |  Gets the time from pool.ntp.org server |

# ESP-xxx Messages
The commands sent from the ESP to receiving device (**Docklight**) and example returned strings
*	esp:ssid=xxxxxx // The SSID the ESP is connected to
*  	esp:ip address=192.168.1.16 // The IP address the ESP is connected to. If we get an IP address then we're connected to the internet
* 	esp:ntp offset=-25200 // the timezone current offset
* 	esp:ntp epoch=1625388728
* 	esp:ntp day=Sunday
* 	esp:ntp time=21:04:59
* 	esp:weather id=800
* 	esp:weather main=Clear
* 	esp:description=clear sky
* 	esp:icon=01d
* 	esp:temp=69.62
* 	esp:feels like=69.06
* 	esp:temp min=58.44
* 	esp:temp max=90.73
* 	esp:humid=59
* 	esp:wind=5.01
* 	esp:timezone=-25200
* 	esp:date receiving=07:52:01
* 	esp:sunrise=04:43:52
* 	esp:sunset=19:02:51
* 	esp:year=2021
* 	esp:city=Wildomar

