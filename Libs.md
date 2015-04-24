In this page are provided links and general description of external (jar) libraries used in this projet:
* [IMCJava](https://github.com/LSTS/imcjava)
<br>
Java Bindings for IMC Message Protocol. This is the library used for handling communications.
* [Otto](http://square.github.io/otto/)
<br>
Otto is an event bus designed to decouple different parts of your application while still allowing them to communicate efficiently.
<br>
Forked from Guava, Otto adds unique functionality to an already refined event bus as well as specializing it to the Android platform.
<br>
Otto is the library used for handling in app communications between Fragments/Activities. It's choice was moved by lack of reliability on Android's fragmented versions of event bus and lack of a central simple to use event bus.
* [SimpleMjpegView](https://bitbucket.org/neuralassembly/simplemjpegview)
<br>
Simple Mjpeg-streaming viewer for android.
<br>
Used because of lack of native Android support for video streaming from HTTP Protocol and Mjpeg Codec with UDP packages. The RTSP over TCP with H264 Codec isn't realiable for this project