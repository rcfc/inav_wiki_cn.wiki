### iNav从这里开始

## 哪里下载?!
下载最新的chrome app [iNav Configurator](https://chrome.google.com/webstore/detail/inav-configurator/fmaidjmgkdkpafmbnmigkpdnpdhopgel)。这是iNav电脑端的刷机和调参软件。 

第一次刷完固件，iNav会自动检测电子罗盘、GPS、空速计是否存在。如果在传感器界面上显示红色图标（表示未检测到某个传感器），并且在`硬件健康`显示失败。把飞控断电重启将会解决这个问题。

通过右侧的导航条，你会发现很多有用的信息。

### 哪些应用需要哪些硬件。

* 多轴飞行器需要：GPS、电子罗盘（指南针）、气压计。
* 固定翼：GPS。（同时可以接入电子罗盘和气压计，但不是必须的。）

### Naze32、CC3D和其他以STM32F1为CPU构架的飞控软件限制。 

* 除了LTM协议，其他数传协议被取消。
* 只支持UBlox的GPS协议。
* 不支持超声波测距。
* 不支持自动磁偏角的矫正。
* 不支持LED灯条。
* 只支持SBUS、Spektrum和IBus 串行接收机协议。
* 完整的列表请见到[这里](https://github.com/iNavFlight/inav/wiki/Hardware-and-feature-support-map)

以上这些限制，可以通过自行下载、编译固件来达到支持。（由于STM32F1构架的CPU内部Flash已经捉襟见肘，所以你可以取消部分功能，来腾出空间加入对你有用的功能）。阅读这里：[在windows上编译固件](https://github.com/iNavFlight/inav/blob/master/docs/development/Building%20in%20Windows.md)。或者自行设置iNav的编译环境[Virtualbox](https://github.com/iNavFlight/inav/wiki/Making-a-new-Virtualbox-to-make-your-own-INAV)。此外[安全的添加和删除某些功能](https://github.com/iNavFlight/inav/blob/master/docs/Features%20safe%20to%20remove%20and%20add.md) （这份列表并不全面，还有很多功能可以禁用。可以自由的添加到以上列表内。）


[在YouTube上有下载和编译iNav的视频教程。](https://youtu.be/n3Z1fOQJAg8)

## GPS
iNav 支持 Ublox, DJI NAZA, NMEA, multiwii's i2c-nav board 和 MultiWiiCopter's i2c-gps 模块。

已通过测试的基于M8N内核的GPS模块 (例如[Ublox NEO-M8N](http://m.banggood.com/Ublox-NEO-M8N-Flight-Controller-GPS-with-Protective-Shell-for-PIX-PX4-Pixhawk-p-1005394.html?AID=12202217&PID=3836173&SID=ikzicawnsk0004o402ecu&source=affiliate&utm_source=Banggood_CJ&utm_medium=commission_junction&utm_campaign=OpenPilot&utm_content=sandy) 和 [北天 BN-880](http://m.banggood.com/UBLOX-NEO-M8N-BN-880-Flight-Control-GPS-Module-Dual-Module-Compass-p-971082.html))
但是 M6N 和 M7N 也一样能兼容使用。

iNav默认的配置是使用uBlox作为GPS的协议。你不再需要用u-center去调整GPS的参数。

要注意的是有些飞控会干扰GPS，从而导致卫星数量较少，或者压根无法收到卫星。这种情况下尽可能的让GPS远离飞控或者其他容易产生干扰的硬件。

你可以阅读如何配置GPS模块，用于iNav的应用。[在这里](https://github.com/iNavFlight/inav/wiki/GPS--and-Compass-setup)


## 备注 / 常见问题

* 过老的iNav调参软件，在[这里](https://chrome.google.com/webstore/detail/inav-configurator/fmaidjmgkdkpafmbnmigkpdnpdhopgel)确定你的调参软件是否过时。如果过时了，请参数老版本，并重新安装新的版本。
* 不能激活导航模式，[见这里](https://github.com/iNavFlight/inav/wiki/Navigation-modes)寻找可能的原因。
* 在iNav调参软件中，不能显示每一颗卫星的的信号强度，取而代之的是第一个卫星的HDOP定位强度的信息。[HDOP](https://en.wikipedia.org/wiki/Dilution_of_precision_%28GPS%29)
* iNav只有一种PID控制法，名字叫fp-pid。
* iNav有额外的安全措施，以防止你的飞机意外解锁。这些都是被命令行参数`Nav_extra_arming_safety`所控制。默认该配置为激活状态。 
1. GPS还未3D定位。定位数量由`Nav_extra_arming_safety`
2. 在解锁之前，打开了导航模式了。
* iNav比起CleanFlight还有一些GPS模式，名字有点差异。阅读[这里](https://github.com/iNavFlight/inav/wiki/Navigation-modes) 
* 如果你的多轴飞行器，上下跳跃不稳定。意味着 



* If your copter is toilet-bowling, which means, in the beginning it holds its position and then starts to make bigger and bigger circles, you probably have your magnetometer not calibrated correctly or it’s seeing the magnetic field of you power lines or the beeper.  
If you are using your FC onboard mag, try to place the the FC as far away as possible from the magnetic interference causing parts e.g. mounting it on/under the top plate on small racers.

* No GPS lock after setting it up and the GPS icon lights up green are often due to electric noise from flight controller or other equipment such as 1.2ghz video TX. Try getting the GPS on a mast and also you can shield using alufoil or copper foil.

* Barometer is held at 0 meter until first arm, this is to ensure that it starts at 0 meter instead of 10 meters because of temperatur drift. ( This is why raising your flightcontroller while connected to configurator it shows increasing altitude but then is dragged to 0 meter )

**Checklist if you're having issue with something:**

1. Try and look through the wiki regarding the issue you have. You can also search the Wiki.
1. Read the first post [rcgroups Cleanflight iNav thread](http://www.rcgroups.com/forums/showthread.php?t=2495732). Also read the last 5 pages in the thread to see if someone else has already mentioned it. Also try and search in the thread.
1. Explain your issue, include CLI dump and blackbox log if you have a logger. Mention what you have tried, and also if it's working as intended in stock Cleanflight / Earlier versions of iNav
1. [Template for asking for help](http://www.rcgroups.com/forums/showpost.php?p=35637535&postcount=7930)