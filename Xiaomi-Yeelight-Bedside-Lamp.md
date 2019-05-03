# Description 

JSON payloads and responses that are available for `yeelink.light.bslamp1`

Acquired by reverse engineering app -> device communication and inspecting firmware file.

Some methods have duplicates in the list. Probably they act differently and accept different argument lengths.

### miIO.info

Request:
```json
{
  "id":581,
  "method":"miIO.info",
  "params":[]
}
```

Response:
```json
{
  "result":{
    "life":6955,
    "token":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "mac":"AA:BB:CC:DD:EE:F1",
    "fw_ver":"1.5.9_0170",
    "hw_ver":"MTK7697",
    "uid":"1971339949",
    "model":"yeelink.light.bslamp1",
    "wifi_fw_ver":"20180702211408",
    "config_type":"app",
    "ap":{
      "rssi":-52,
      "ssid":"WiFi",
      "bssid":"AA:BB:CC:DD:EE:F0"
    },
    "netif":{
      "localIp":"192.168.1.2",
      "mask":"255.255.255.0",
      "gw":"192.168.1.1",
      "gw_mac":"AA:BB:CC:DD:EE:FF"
    },
    "mmfree":55168
  },
  "id":581
}
```

## OTA
### miIO.get_ota_state
Request:
```json
{"id":451,"method":"miIO.get_ota_state","params":[]}
```

Response:
```json
{"result":["idle"],"id":451}
```

### miIO.ota_install
### miIO.get_ota_progress

Request:
```json
{"id":451,"method":"miIO.get_ota_progress","params":[]}
```

Response:
```json
{"result":[101],"id":451}
```
### miIO.ota

## Other
### miIO.xgetKeys
### miIO.xdel
### miIO.xset
### miIO.xget
### miIO.config_router
Request:
```json
{
  "id":451,
  "method":"miIO.config_router",
  "params":[ ???? ]
}
```

### miIO.stop_diag_mode
### miIO.bind_stat
Request:
```json
{"id": 451, "method": "miIO.bind_stat", "params": []}
```

Response:
```json
{"result":["ok"],"id":451}
```
### miIO.restore
### miIO.get_disable_local_restore
### bind_key
Request:
```json
{"id": 451, "method": "bind_key", "params": []}
```

Response:
```json
{"result":["ok"],"id":451}
```
### miIO.reboot
### miIO.config
### miIO.disable_local_restore
### miIO.wifi_assoc_state
### miIO.info
### miIO.stop_cf
### miIO.adjust_color
### miIO.set_ps
### miIO.set_hsv
### miIO.adjust_ct
### miIO.set_test
### miIO.set_xy
### miIO.set_name
### miIO.set_music
### miIO.cron_del
### miIO.toggle
### miIO.start_cf
### miIO.set_rgb
### miIO.adjust_bright
### get_aging_status
Request:
```json
{"id": 451, "method": "get_aging_status", "params": []}
```
Response:
```json
{"result":[0, 5, 1],"id":451}
```
### miIO.set_scene
### miIO.set_power
### miIO.miio_test_exit
### miIO.cron_get
### miIO.set_bright
### miIO.set_adjust
### miIO.set_ct_abx
### miIO.get_ps
### miIO.cron_add
### miIO.miio_test
### miIO.set_default
### miIO.get_prop

## Bluetooth
### miIO.bleEvtRuleAdd
### miIO.bleGetNearbyBandList
### miIO.bleScan
### miIO.ble_get_version
### miIO.bleCharRead
### miIO.ble_alive_dev
### miIO.bleSetBandNearbyMode
### miIO.bleEvtRuleDel
### miIO.bleSetIosNearbyMode
### miIO.ble_get_list
Hangs when executed
### miIO.ble_keepalive_test
### miIO.ble_dbg_tbl_dump
### miIO.ble_dbg_tbl_dump
### miIO.setBleDev
### miIO.ble_get_version
Request:
```json
{"id": 451, "method": "miIO.ble_get_version", "params": []}
```
Response:
```json
{"result":["1.5.9_0170"],"id":451}
```
### miIO.ble_alive_dev
### miIO.ble_get_list
### miIO.ble_get_version
### miIO.bleConnect
### miIO.ble_get_list
### miIO.bleAdv
### miIO.bleStartSearchBand
### miIO.ble_alive_dev
### miIO.bleConnect
