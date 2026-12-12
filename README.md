# What is "3Dsyogi"

We made "3D syogi" on either software and hardware.In recent years,There are alot of 3D board games.
for example 3Dches,3Dothello,and so on.But, We couldn't find "3D syogi",so we decide to mede "3Dsyogi".
The software, 3Dgraphic is made by "Unity".
The hardware, electric circuit is designed on "KICAD".We use "ESP32-S3-DevKitC-1-N8R8 ESP32-S3-WROOM-1" [1]
to control the circuit and to get and send infometion of sensors.Also we write program of control ESP32 by Alduino language.
We use serial communication between hardware and software.The infomation which is ESP32 got send for Unity on realtime,
and to influence the graphic by Unity.
<p align=center>
  <img width="680" height="404" alt="画像" src="https://github.com/user-attachments/assets/fb14c196-818f-48e0-8f64-d19dbb050368" />
  <img width="680" height="510" alt="Image" src="https://github.com/user-attachments/assets/15fef266-f157-4b85-957b-69cdaa12733a" />
</p>

# The technology of hardware 
The way of ditecting peice of syogi,we use hole sensor "AH49HZ3-G1".[2] if magnet is into the peises of syogi,
we can measure the Magnetic flux density of the magnet by the hall sensor.Also if Vary the magnetic flux density for each piece,
we can get vary of output voltage by hall sensor.By using this method, we can distinguish the pieces.In syogi, it have very inportant consept "nari". It's like "promotion" in chess. In this rule,we turn over the piece so the direction of Magnetic flux　will
turn over,too.so we can get infomation of "nari" by holesensor.In this game,we need  able to distinguish whose piece it is,so we drow harf of the piece bluck.
In this way, we can distinguish the pieces ,but ESP32 couldn't get data of sensors,becouse there are a lot of sensor ,and there aren't enough I/O pins.So we use "sensor matrix". 

# 
[1]"ESP32-S3-DevKitC-1-N8R8 ESP32-S3-WROOM-1" is one of micro computer board. It equip with microcomputer chip "ESP32 S3".
This chip is one of ESP32 series which designed by "Espressif Systems"."ESP32-S3-DevKitC-1-N8R8"have 36 GPIO pins. Also,it equip
8MB ROMs and 8MB RAMs. Proscssor　of the micro conputer is 32bit and witch frequency of prosess is 240MHz. So it can operat in big projects like this by the strong computing power.
<br>
[2]"AH49HZ3-G1"is one of hall sensor. if this sensor into the magnetic field, it output data by magnetic field.
this sensor is type of linear sensor so the data witch output is analog. 
Also if this sensor into positive direction magnetic field,it output more than threshold.And it's also into negative direction magnetic field,it'll output less then threshold.
threshold of this sensor is senter voltage between from GND to Vcc.
In tis project,it applyed voltage to Vcc 5V and to GND 0V. So, the threshold voltage will be 2.5V.

# Other
<img width="177" height="186" alt="IMG_6144" src="https://github.com/user-attachments/assets/04c8b4db-83b4-4373-9150-0a3b0b0203a1" />
If you want to understand the detail of software,Please scan this QRcode.
