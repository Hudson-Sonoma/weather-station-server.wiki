```
title Weather Station Setup

Sensor->Sensor: Idle

opt Both buttons pressed
  note over Sensor: Start Captive Config

  Phone->Sensor: Connect to Captive Config
  Sensor->Phone: Configure me!
  note over Phone: Pick AP, email, etc.
  Phone->Sensor: Settings
  
  note over Phone, Sensor: Stop Captive Config

  alt WiFi Picked
    note over Sensor: Connect to AP
    Sensor->Server: 123ABC belongs to someone@somewhere.net
    note over Server: Register 123ABC to someone@somewhere.net
    Server->Phone: Email to someone@somewhere.net
    Server->Sensor: Sweet
    note over Sensor: Store AP Info, disconnect
    
  else Stand Alone
    note over Sensor: Store email address for later
  end
  
end
```