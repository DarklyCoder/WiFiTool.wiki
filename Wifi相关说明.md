# Wifi相关说明：

## 前置知识：

### 相关类：

|名称|功能|
|---|---|
|WifiManager|Wifi统一管理类，进行各种Wifi操作|
|WifiInfo|描述当前连接的Wifi热点信息|
|WifiConfiguration|Wifi网络配置信息|
|ScanResult|描述扫描出的wifi热点的信息|

### 相关属性

|名称|功能|
|---|---|
|networkId |连接到wifi时，将生成networkId；不同热点，networkId不同且唯一；通常为大于0的整数，出厂后第一个连接上的wifi的networkId为0；小于0的networkId没有意义，连不上；|
|SSID |热点名称，可重复，WifiInfo中的SSID包含了双引号，匹配时需要注意；ScanResult中的SSID不包含双引号；|
|BSSID|一个wifi热点可能有多个AP点，如一个wifi有4个AP点，将有4个ScanResult；类似MAC地址，与SSID一起作为唯一标示；|

### 加密类型

|名称|功能|
|---|---|
|OPEN|开放网络，无加密|
|WEP|已不推荐|
|WPA/WPA2|目前使用最广泛|
|EAP|企业常用|

## Wifi使用

### 获取WifiManager

```
WifiManager wifiManager= (WifiManager) getApplicationContext().getSystemService(Context.WIFI_SERVICE);
```

### WifiManager提供的方法

|方法|功能|
|---|---|
|boolean setWifiEnable(boolean) |控制系统Wifi开关|
|boolean startScan() |扫描Wifi|
|List&lt;ScanResult&gt; getScanResults() |获取扫描的Wifi列表|
|List&lt;WifiConfiguration&gt; getConfiguredNetworks() |获取已经连接过的Wifi配置信息|
|WifiInfo getConnectionInfo() |获取当前连接的Wifi信息|
|boolean addNetwork(WifiConfiguration)|添加Wifi配置|
|boolean enableNetwork(WifiConfiguration.networkId, true)|连接Wifi|
|boolean removeNetwork(WifiConfiguration.networkId)|删除网络配置|
|boolean disableNetwork(WifiConfiguration.networkId)|禁用网络|
|boolean disconnect()|断开Wifi连接|

### 使用广播监听状态

* WifiManager.WIFI_STATE_CHANGED_ACTION; wifi开关变化广播
* WifiManager.SCAN_RESULTS_AVAILABLE_ACTION; 热点扫描结果通知广播
* WifiManager.SUPPLICANT_STATE_CHANGED_ACTION; 热点连接结果通知广播
* WifiManager.NETWORK_STATE_CHANGED_ACTION; 网络状态变化广播（与上一广播协同完成连接过程通知)

部分状态变化如下：

#### 密码输入错误时：
```
(NETWORK_STATE_CHANGED_ACTION): SCANNING -》CONNECTING -》AUTHENTICATING -》DISCONNECTED

(SUPPLICANT_STATE_CHANGED_ACTION):                        ASSOCIATING -》ASSOCIATED -》FOUR_WAY_HANDSHAKE -》DISCONNECTED
```

#### 密码输入正确时：
```
(NETWORK_STATE_CHANGED_ACTION): SCANNING -》CONNECTING -》AUTHENTICATING -》CONNECTING -》 OBTAINING_IPADDR -》CONNECTED

(SUPPLICANT_STATE_CHANGED_ACTION):                        ASSOCIATING -》ASSOCIATED -》FOUR_WAY_HANDSHAKE -》GROUP_HANDSHAKE -》 COMPLETED
```

#### 移除网络：
```
(NETWORK_STATE_CHANGED_ACTION): CONNECTED -》DISCONNECTED -》SCANNING

(SUPPLICANT_STATE_CHANGED_ACTION):           DISCONNECTED -》SCANNING
```

### 特殊说明：

1. Android6.0 之后 WiFi机制有了变化，如果连接的WiFi没有网络，那么系统会自动切换WiFi;
2. Android6.0 之后 ，由于权限调整，普通APP在使用 `WifiManager` 时只能删除和更新当前APP创建的网络；
3. 部分小米手机上调用 `disableNetwork` 会有弹框提示，如果周围有多个wifi会造成多次弹框提醒；
4. 广播 `NETWORK_STATE_CHANGED_ACTION` 会发多次 `CONNECTED` 消息，注意去重；
