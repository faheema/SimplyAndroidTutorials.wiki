Android Studio Setup in Windows

1.	Install Java:
First, check if you have the Java Developer Kit (JDK) version 6.0 or greater already installed.
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
<div>
<a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"><img src="https://github.com/faheema/images/blob/master/jdk_download.png" align="centre" height="300" width="400" ></a>
</div>
 
2.	Set JAVA_HOME
I.	Select Computer from your Start Menu or right click it on your desktop. 
<div>
<a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"><img src="https://github.com/faheema/images/blob/master/windows_env.png" align="centre" height="300" width="400" ></a>
</div>
II.	Select System properties -> Advanced system settings -> Environment variables
<div>
<a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"><img src="https://github.com/faheema/images/blob/master/windows_env2.png" align="left" height="300" width="400" ></a>
<a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"><img src="https://github.com/faheema/images/blob/master/windows_env3.png" align="right" height="300" width="400" ></a>
</div>	 
 
3.	Install Android Studio:
a.	Navigate e Android developers site http://developer.android.com/index.html
b.	Start SDKManager as shown below:
<a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"><img src="https://github.com/faheema/images/blob/master/downloadsdk.png" align="centre" height="300" width="400" ></a>
c.	 
d.	Install 
i.	Latest SDK tools
ii.	Platform tools
iii.	SDK Build tools
iv.	Select  the Android 5.0.1(API 19) of any OS versions of your choice 
v.	SELECT: ● Intel x86 Atom System Image ● Google APIs (x86 System Image) 
vi.	Select in Exras: ● Android Support Repository ● Android Support Library
e.	 
4.	Now set up the ADB path in Environment variables
a.	Go to environment variable same as you did in Step 2, Now create new variable – ADB_HOME  set the value to <SDK location> \platform-tools
5.	 Now your Setup is complete, happy learning Android!! 