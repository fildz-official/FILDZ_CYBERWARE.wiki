# Properties
## fullname
Displays the entire name of the cyberware e.g., "OLED DISPLAY 0.96” 128x64 REV 1.0".  
`cyberos.cyberware.fullname`

## type
Defines the cyberware type e.g., "BUTTON".  
`cyberos.cyberware.type`

## id
Unique ID of the cyberware e.g., b'OF889A'.  
`cyberos.cyberware.id`

## name
Combines _type_ and _id_. Used for AP SSID e.g., "BUTTON-OF889A".  
`cyberos.cyberware.name`  
`cyberos.cyberware.name = value`

## version
Version of the cyberware e.g., "1.0".  
`cyberos.cyberware.version`

## status
Display real-time status of the cyberware e.g., "OK", "PAIRING". Status is displayed when the user is connected to cyberware via the web console.  
`cyberos.cyberware.status`  
`cyberos.cyberware.status = value`

## mac_private
Private MAC address e.g., b'\x9c\x9c\x1f\xXX\xXX\xXX'. This MAC address is set on the STA interface and is used for communication between paired cyberwares.  
`cyberos.cyberware.mac_private`

## mac_private_str
Private MAC address as string e.g., "9C:9C:1F:XX:XX:XX".  
`cyberos.cyberware.mac_private_str`

## mac_public
Public MAC address bytearray(b'\x9e\x9c\x1f\x00\x00\x00'). This MAC address is hardcoded to every cyberware and set on the AP interface. It is used for just one thing - pairing. When cyberware starts to send pairing requests, it is sending them to a public MAC address.  
`cyberos.cyberware.mac_public`

## mac_public_str
Public MAC address as string "9E:9C:1F:00:00:00".  
`cyberos.cyberware.mac_public_str`

## power_button
Single power button that is integrated into every cyberware. Primarily used for pairing and to enable/disable AP.  
`cyberos.cyberware.power_button`

## buzzer
Single buzzer that is integrated into every cyberware. Primarily used to notify user when cyberware is powered on, on successful pairing etc.  
`cyberos.cyberware.buzzer`

## pixel
Single WS2812 that is integrated into every cyberware. Primarily used to identify the module AP via blinking colors.  
`cyberos.cyberware.pixel`