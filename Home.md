**Wifi**

**Open Wi-Fi (No Password) - Personal**

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/d18dd590-f8d4-4bdb-a090-5d8a39f1c0b6)

we can see some search performed by the other user

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/b3c92c7c-046b-4c98-a159-bfefec0d7f15)

some other users are there too .

b. Wi-Fi with WPA2 – Personal (As an insider) a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

**Wi-Fi with WPA2 – Personal (As an insider)**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured

A probe request

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/78e6b965-20cd-47aa-bb3b-66423af77b58)

A probe request is a type of WiFi management frame that is used for network discovery. When a device wants to connect to a WiFi network, it sends out a probe request to all available network access points (APs) in its range.

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/70105376-f26e-4d61-8362-2800c46ade9f)

so in the above image we can see that details of the wifi such as data rate current channel etc.

A probe response

A probe response is a frame sent by a wireless access point in response to a probe request from a wireless client device. The probe response contains information about the wireless network, helping the client device decide whether to connect to that particular network.

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/63b1489d-1b05-4c5b-8392-89f5ea49e628)

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/e647051c-4bee-4e10-b547-d2e249fba5f4)

the probe response contains much more information than probe request it also contains different encryption supported by the wifi AP

After this authentication request is send for connecting

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/8f4b1517-2b2e-4df8-ae7e-004bf3829e91)

if analyze the packet carefully we can see the time stamp the algorithm used .

Association request

An association request in Wi-Fi is a message sent by a client device to a Wi-Fi access point, indicating the client's desire to join or associate with the wireless network. The association process is a crucial step in establishing a connection between a Wi-Fi client (such as a laptop, smartphone, or tablet) and an access point.

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/dcfdcf4e-17d0-446a-a44f-e835f4e15232)

Association response

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/8bf29f06-35c4-4b8f-88fc-928d655e7c18)

An Association Response frame in Wi-Fi is sent by the access point in response to an Association Request frame from a client device. The Association Response frame contains information that informs the client whether its request to associate with the wireless network was accepted or rejected.

4 way handshake EAPOL

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/51a08113-9e14-4b52-987d-52b9a135c724)

it can some info about the keys used and encrypted keys

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/a6a0fc81-7a0b-4861-bf78-5a8d8d484d90)

Client making HTTPS request using Web Browser

**Wi-Fi with WPA2 – Personal (As an outsider)**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process. c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

Beacon frame

A Beacon frame is a type of management frame in Wi-Fi networks that is periodically transmitted by wireless access points (APs) to announce their presence and provide information about the network. Beacons are part of the fundamental functions in a Wi-Fi infrastructure, helping client devices discover and connect to available wireless networks

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/2fa91bed-1270-4e80-8cc8-fabe144829a1)

we can get some basic info about the WIFI by analyzing the beacon frame

A probe request is a type of WiFi management frame that is used for network discovery. When a device wants to connect to a WiFi network, it sends out a probe request to all available network access points (APs) in its range.

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/4f7a5e3b-c3a0-4ce5-9fe8-6d187cd2f840)

so in the above image we can see that details of the wifi such as data rate current channel etc.

A probe response

A probe response is a frame sent by a wireless access point in response to a probe request from a wireless client device. The probe response contains information about the wireless network, helping the client device decide whether to connect to that particular network.

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/6c6d01b3-6700-4b7f-90ad-009f8ac8134b)

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/34128259-b9ee-4b68-b409-90a5127ab632)

the probe response contains much more information than probe request it also contains different encryption supported by the wifi AP

Acknowledgement

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/db6ac836-d2c6-401f-8623-269c46a15762)

**Wi-Fi with WPA2 – Enterprise**

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

Beacon Frame

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/49c9e106-ea07-4668-8734-765246965fb6)

probe request

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/096b9b9f-8eb9-40f6-9971-f578e0e09287)

probe response

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/ebeb03c9-4cb7-4486-860e-45092480a6f2)

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/bb2dda63-f619-4cfa-8f2b-65e94f6e1d2d)

Acknowledgement

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/ca8e3452-e5ab-460b-a551-717350278749)

Authentication

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/cd722e7f-e651-4544-92e2-e0579b15818d)

Request Identity

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/158bc598-ad42-4e94-8151-86a32279e988)

In WPA2-Enterprise and WPA3-Enterprise, the authentication process often involves an EAP method such as EAP-TLS (Transport Layer Security), EAP-PEAP (Protected Extensible Authentication Protocol), or EAP-TTLS (Tunneled Transport Layer Security). During this process, the client device may initiate a request for identity information as part of the authentication exchange.

Response identity

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/242645fa-d3c8-4430-a0fe-4370221b4143)

we are getting the response for the requested identiy

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

**Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.**

![image](https://github.com/sabu4947/Experiment-11---Analyzing-various-Wi-Fi-Traffic-and-performing-wardriving/assets/54542719/77923a9c-44e7-46ea-9b1c-b0009530483b)









