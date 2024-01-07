## magneticHeadingとtrueHeading

magneticHeadingとtrueHeadingは、方向を示すために使用される2つの異なる種類の方位です。

magneticHeading: これは地磁気に基づいた方位です。つまり、地球の磁場が示す北を基準とした方位角です。この値は地磁気の影響を受けるため、地理的な位置や地磁気の変動によって異なります。

trueHeading: これは地理的な北極（真北）を基準とした方位角です。真北は地球の回転軸に基づいているため、地磁気の影響を受けません。しかし、真北を正確に求めるには、デバイスの現在位置と地磁気の偏差を考慮する必要があります。

今回はより正確な北からの値を求めるためにtrueHeadingを利用する。

### 取得の仕方

#### - iOS: CoreLocation ライブラリのCLLocationManagerを使う。`CLHeading.trueHeading`で簡単に取得できる。

```swift
public func locationManager(_ manager: CLLocationManager, didUpdateHeading newHeading: CLHeading) {
    eventSink?(newHeading.trueHeading)
}
```

#### - Android: android.hardware.Sensor ライブラリの`Sensor.TYPE_HEADING`を使う。

```kotlin
override fun onAttachedToEngine(flutterPluginBinding: FlutterPlugin.FlutterPluginBinding) {
    context = flutterPluginBinding.applicationContext
    sensorManager = context?.getSystemService(Context.SENSOR_SERVICE) as SensorManager
    headingSensor = sensorManager?.getDefaultSensor(Sensor.TYPE_HEADING)
}
```

しかし、`Sensor.TYPE_HEADING`はAPI33から追加された上に、搭載されているAndroidデバイスはまだ少ない。よって、
ほとんどの場合は`Sensor.TYPE_ROTATION_VECTOR`を使って自分で計算する必要がある。