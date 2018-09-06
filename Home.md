                  
# DIY LIFI speaker
LiFi(Light fidelity) is a new technology for wireless communication which uses light to to transmit data between two devices.In terms of technology is similar to Wifi.The main difference between Lifi and Wifi is that wifi uses radio frequency to transmit data whereas lifi uses light to transmit data.My project deals with a simple prototype which consists of a lifi transmitter and a receiver which can be built with less than 10$(usd).several advantages like working across higher bandwidth[citation needed], working in areas susceptible to electromagnetic interference (e.g. aircraft cabins, hospitals) and offering higher transmission speeds. The technology is actively being developed by several organizations across the globe.

![1-13-800x232](https://user-images.githubusercontent.com/37603626/45172838-1bd04180-b224-11e8-9504-c92e9df69f59.jpg)

## COMPONENTS REQUIRED
![parts-list-3](https://user-images.githubusercontent.com/37603626/45178062-5b058f00-b232-11e8-805f-35538882b86c.jpg)



## TRANSMITTER CIRCUIT AND WORKING

Fig. 3 shows the circuit of the Li-Fi dongle. It uses three common-emitter (CE) amplifiers connected in parallel to amplify the input audio signal. The Li-Fi speaker is designed by connecting the output of a 3V, 200mA solar cell array to a speaker’s audio input. For this, connect the terminals of the solar panel to a 3.5mm female audio socket. Then, connect the 3.5mm audio jack from the speaker to the female socket.

![3-9-800x356](https://user-images.githubusercontent.com/37603626/45173171-04458880-b225-11e8-850b-6bc3b743636c.jpg)



## PCB DESIGN AND FABRICATION
The above illustrated circuit is made into a pcb by first designing its schematic in eagle cad software and then converting into board layout.Fig 4 illustrates schematic design and Fig 5 illustrates its board layout.

![aal](https://user-images.githubusercontent.com/37603626/45175164-4fae6580-b22a-11e8-9ec5-70c502133d4b.jpg)            
### Fig 4: PCB schematic using eagle cad software
![untitled](https://user-images.githubusercontent.com/37603626/45176315-378c1580-b22d-11e8-9083-e796310619cf.jpg)
### Fig 5: PCB board layout using eagle cad software

## PCB fabrication
The pcb which is designed in the eagle cad software is fabricated into a pcb using etching process.This process is a cost effective method for prototyping a pcb.The process involves 4 steps


### 1.Pressing
* This process involves printout of eagle cad design on a photo glossy paper and then pressing it against the copper clad with iron box and because of the heat,the ink on paper is tranferred on the copper clad.
### 2.Etching
* In this step the unwanted copper layer other than circuit is removed by dissoving the copper clad in the ferrous chloride solution.
### 3.Scrubbing
* In this step the ink which is remaining on the copper tracks is removed by rubbing against scrub
### 4.drilling and soldering the components
* The pcb is drilled using drilling machine and components are soldered according to the circuit.

![6b4c2d3d-5c71-455f-8926-0accfcb7ad93](https://user-images.githubusercontent.com/37603626/45177047-71f6b200-b22f-11e8-88a9-8eb5f26e8e06.jpg)
### Fig 6:The printout of board layout and copper clad

![7832b032-5604-4b3c-a0c7-a7e323797f1b](https://user-images.githubusercontent.com/37603626/45177105-96528e80-b22f-11e8-9f36-a6a749aab6e6.jpg)
### Fig 7:Pressing with iron to transfer ink from paper to copper clad

![af24b09d-2e83-4a3e-ae53-b7332d6bd296](https://user-images.githubusercontent.com/37603626/45177210-f0ebea80-b22f-11e8-86cf-daaeb565a78f.jpg)
### Fig 8:post ink transfer marking the tracks which are not properly transferred using marker

![00fb1d5e-b205-4826-93cc-fdc80a952e8e](https://user-images.githubusercontent.com/37603626/45177286-2abcf100-b230-11e8-866e-9342eb2f9395.jpg)
### Fig 9:PCB which is properly etched and scrubbed is drilled using drilling machine

![8fdff706-6fca-4859-aabb-55248a3acb52](https://user-images.githubusercontent.com/37603626/45177784-8a67cc00-b231-11e8-8f59-1df6f9e9a7a4.jpg)
### Fig 10:PCB soldered with components 

![2b931837-1116-4812-b953-e89a26ddbf3a](https://user-images.githubusercontent.com/37603626/45177795-93589d80-b231-11e8-91c5-92496c6d7e29.jpg)
### Fig 11:Final transmitter dongle with audio cable and 9v battery.

## RECEIVER
The receiver part consists of a pre amplified speaker connected to 3v solar panel.
