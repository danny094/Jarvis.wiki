Release today 06.12.2025
### ***Important***

 The WebUI
is currently only available as a debug monitor and test interface. It has no implemented security mechanisms to allow it to run safely as a private assistant. Use them only for testing.

### *** Install ***

Since this web GUI is currently intended purely for debugging, testing, and monitoring, the installation is quite simple.

* Downloads the WEBUI
* Change to the directory in the terminal
* python3 -m http.server 8080

* Now you can open the UI via `http://LOKALURL:8080`


### ***Debug Logs***

<img width="1409" height="772" alt="Bildschirmfoto 2025-12-06 um 12 06 24" src="https://github.com/user-attachments/assets/cddd4567-fc00-46e9-8c13-61315ddffc47" />

* >_ Opens the debug logs to see what's happening.


### ***Thinkinglayer***

1. The Thinkinglayer shows:
* Hallucination Risk low, medium or High
* Whether a memory retrieval is detected or needs to be stored
* suggested_response_style
* reasoning layer 

<img width="1008" height="240" alt="Bildschirmfoto 2025-12-06 um 12 16 55" src="https://github.com/user-attachments/assets/915586e2-7b4f-4ca5-8597-137cece28cc2" />


### ***Settings***

The settings currently contain only two entries.

* Chat history length (messages in context)
* The slider lets you play between 0-20 messages that are included in the context.

*** API Endpoint ***
* Enter the URL here.

<img width="435" height="354" alt="Bildschirmfoto 2025-12-06 um 12 03 55" src="https://github.com/user-attachments/assets/dfa48541-efa4-483a-8417-8ee3c2935e7f" />


### ***Future***
I am currently actively debugging, which means I will continue to expand the UI.