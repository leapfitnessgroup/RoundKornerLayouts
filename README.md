Round Korner Layouts
===============

Round Korner Layouts is an Android library create to build a layout with the round corners

Screenshots
-----------

![Demo Screenshot 1][1]

Usage
-----

To use Round Korner Layouts library and get your new UI working you only have to use the layout that fit better for you:

* ``RoundKornerFrameLayout`` if you need a ``FrameLayout``

```xml
<com.jcminarro.roundkornerlayout.RoundKornerFrameLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            app:corner_radius="16dp">
            
            [...]
</com.jcminarro.roundkornerlayout.RoundKornerFrameLayout>
```

* ``RoundKornerLinearLayout`` if you need a ``LinearLayout``

```xml
<com.jcminarro.roundkornerlayout.RoundKornerLinearLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            android:orientation="vertical"
            app:corner_radius="16dp">
            
            [...]
</com.jcminarro.roundkornerlayout.RoundKornerLinearLayout>
```

* ``RoundKornerRelativeLayout`` if you need a ``RelativeLayout``

```xml
<com.jcminarro.roundkornerlayout.RoundKornerRelativeLayout
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_margin="8dp"
            app:corner_radius="16dp">
            
            [...]
</com.jcminarro.roundkornerlayout.RoundKornerRelativeLayout>
```


Build from source
-----------------

Use JDK 21 to match CI (minimum JDK 17), Android SDK Platform 36 and Build Tools 36.0.0.
The Gradle 9.4.1 wrapper runs Android Gradle Plugin 9.2.1 with built-in Kotlin 2.2.10.
Both modules compile against API 36 and support API 15 and above.
The sample targets API 36. The library uses API 36 for lint and instrumented tests.

```sh
./gradlew assembleDebug lintDebug
./gradlew :roundkornerlayout:publishToMavenLocal
```

To use the locally published library, add `mavenLocal()` to your dependency
repositories and declare the dependency in your module:

```groovy
dependencies {
    implementation 'com.jcminarro:RoundKornerLayouts:0.4.0'
}
```


Do you want to contribute?
-------------------------------

Feel free to add any useful feature to the library, we will be glad to improve it with your help. I'd love to hear about your use case too, especially if it's not covered perfectly.

Developed By
------------

* Jc Miñarro  - <josecarlos.minarro@gmail.com>

<a href="https://twitter.com/el_joker333">
  <img alt="Follow me on Twitter" src="https://image.freepik.com/iconos-gratis/twitter-logo_318-40209.jpg" height="60" width="60"/>
</a>

License
-------

    Copyright 2017 Jc Miñarro

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

[1]: ./art/screenshot1.png
