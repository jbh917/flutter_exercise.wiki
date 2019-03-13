# **Using the Android, iOS library on the Flutter**

- Flutter에서 메세지 수신 -> 네이티브 프로그래밍 언어(Java, Kotlin, Swift, Objective-C)를 사용하여 작성된 메소드에서 처리 \
-> 결과값을 Flutter로 다시 보냄  

- 메시지와 응답은 비동기적으로 전달  

- 클라이언트 측에서는 MethodChannel을 사용해 메서드 호출에 해당하는 메시지 보냄  

- 플랫폼에서는 MethodChannel(Android), FlutterMethodChannel(iOS)에서 메소드 호출을 수신하고 결과를 되돌림  

# 방법

## 1. 프로젝트 만들기(Battery 상황 확인하는 프로젝트)
앱을 만들 때 기본적으로 Java, Objective-C가 디폴트로 값으로 작성된다.


Kotlin이나 Swift를 사용하려면  


~~~
 flutter create -i swift -a kotlin [project_name]
~~~


## 2. Flutter 작성하기
- 채널을 구성, 배터리 상황을 반환하는 단일 플랫폼 MethodChannel을 사용

- 단일 앱에서 사용 되는 모든 채널 이름은 고유해야한다. 즉 독특한 도메인 접두사로 채널 이름을 하는 것이 좋다. 
(ex. samples.flutter.io/battery)

~~~
import 'dart:async';

import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
...
class _MyHomePageState extends State<MyHomePage> {
  static const platform = const MethodChannel('samples.flutter.io/battery');

  // Get battery level.
}
~~~

- 메소드 채널에서 String을 통해 호출 할 메소드(ex. getBatteryLevel) 호출

- 호출 실패 할 경우를 대비해 try-catch문으로 작성

- 반환된 결과를 사용해 setState에서 상태 업데이트

~~~
  String _batteryLevel = 'Unknown battery level.';

  Future<void> _getBatteryLevel() async {
    String batteryLevel;
    try {
      final int result = await platform.invokeMethod('getBatteryLevel');
      batteryLevel = 'Battery level at $result % .';
    } on PlatformException catch (e) {
      batteryLevel = "Failed to get battery level: '${e.message}'.";
    }

    setState(() {
      _batteryLevel = batteryLevel;
    });
  }

~~~

- 마지막으로 Build에서 메소드를 바꿔 인터페이스 변경

~~~
@override
Widget build(BuildContext context) {
  return Material(
    child: Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.spaceEvenly,
        children: [
          RaisedButton(
            child: Text('Get Battery Level'),
            onPressed: _getBatteryLevel,
          ),
          Text(_batteryLevel),
        ],
      ),
    ),
  );
}

~~~

## 3-a. Java를 사용하여 Android 구현

- android 폴더에서 MainActivity.java 열기

~~~
import io.flutter.app.FlutterActivity;
import io.flutter.plugin.common.MethodCall;
import io.flutter.plugin.common.MethodChannel;
import io.flutter.plugin.common.MethodChannel.MethodCallHandler;
import io.flutter.plugin.common.MethodChannel.Result;

public class MainActivity extends FlutterActivity {
    private static final String CHANNEL = "samples.flutter.io/battery";

    @Override
    public void onCreate(Bundle savedInstanceState) {

        super.onCreate(savedInstanceState);
        GeneratedPluginRegistrant.registerWith(this);

        new MethodChannel(getFlutterView(), CHANNEL).setMethodCallHandler(
                new MethodCallHandler() {
                    @Override
                    public void onMethodCall(MethodCall call, Result result) {
                        // TODO
                    }
                });
    }
}

~~~

- 채널 이름은 Flutter에서 사용된것과 동일한 채널이름을 사용해야 한다.

~~~
private int getBatteryLevel() {
  int batteryLevel = -1;
  if (VERSION.SDK_INT >= VERSION_CODES.LOLLIPOP) {
    BatteryManager batteryManager = (BatteryManager) getSystemService(BATTERY_SERVICE);
    batteryLevel = batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY);
  } else {
    Intent intent = new ContextWrapper(getApplicationContext()).
        registerReceiver(null, new IntentFilter(Intent.ACTION_BATTERY_CHANGED));
    batteryLevel = (intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1) * 100) /
        intent.getIntExtra(BatteryManager.EXTRA_SCALE, -1);
  }

  return batteryLevel;
}

~~~

- onMethodCall 에 결과 적용
~~~
@Override
public void onMethodCall(MethodCall call, Result result) {
    if (call.method.equals("getBatteryLevel")) {
        int batteryLevel = getBatteryLevel();

        if (batteryLevel != -1) {
            result.success(batteryLevel);
        } else {
            result.error("UNAVAILABLE", "Battery level not available.", null);
        }
    } else {
        result.notImplemented();
    }
}

~~~