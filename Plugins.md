> [Wiki](Home) ▸ **Plugins**

Plugins in EventGhost serve mostly two functionalities:

* They can extend the list of actions EventGhost can handle.
* They can generate events that EventGhost can process, like remote receiver plugins.

And they can do both at the same time.

Please feel free to add links to your work!

## Plugins that come with EventGhost

### Core (always loaded)

* [**EventGhost**](https://github.com/EventGhost/EventGhost/tree/master/plugins/EventGhost) - Here you find actions that mainly control the core functionality of EventGhost.
* [**Mouse**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Mouse) - Gives you actions to control the mouse pointer and emulation of mouse events.
* [**System**](https://github.com/EventGhost/EventGhost/tree/master/plugins/System) - Controls different aspects of your system, like sound card, graphics card, power management, et cetera.
* [**Window**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Window) - Actions that are related to the control of windows on the desktop, like finding specific windows, move, resize, grab text(s) and send keypresses to them.

### General Plugins

* [**Broadcaster**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Broadcaster) - Listens for and Transmits UDP Broadcasts 
* [**Desktop Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DesktopRemote) - Creates a remote-like desktop window.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=513)
* [**Directory Watcher**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DirectoryWatcher) - Monitors a directory and generates events if files are created, deleted or changed in it.
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=2&t=3215)
* ~~[**Dynamic Webserver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DynamicWebserver) - **Obsolete: use Webserver plugin** - Implements a small webserver, that you can use to generate events through HTML-pages.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1610)~~
* [**File Operations**](https://github.com/EventGhost/EventGhost/tree/master/plugins/FileOperations) - File Operations (reading, periodical reading and writing).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=1011)
* [**Multitap**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Multitap) - Adds Multitapper actions 
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1024)
* [**Network Event Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/NetworkReceiver) - Receives events from Network Event Sender plugins. 
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=4&t=959)
* [**Network Event Sender**](https://github.com/EventGhost/EventGhost/tree/master/plugins/NetworkSender) - Sends events to an Network Event Receiver plugin through TCP/IP.
* [**On Screen Explorer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/OSE) - Allows you to create custom On Screen Explorer.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2194)
* [**On Screen Menu**](https://github.com/EventGhost/EventGhost/tree/master/plugins/OSM) - Allows you to create custom On Screen Menu.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1051)
* [**Ping**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Ping) - This plugin generates events when an host become available or unavailable on your LAN. It requires that the hosts you want to test respond to ping requests.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2318)
* [**Process Watcher**](https://github.com/EventGhost/EventGhost/tree/master/plugins/ProcessWatcher) - Generates events if a process is created or destoyed
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=10&t=1207)
* [**Remote Event Mapper**](https://github.com/EventGhost/EventGhost/tree/master/plugins/RemoteEventMapper) - This plugin is designed for easy remapping of events from remote controls.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2921)
* [**Scheduler**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Scheduler) - Triggers an event at configurable dates & times
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=818)
* [**SchedulGhost**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SchedulGhost) - This plugin is designed to easily schedule events
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2740)
* [**Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Serial) - Arbitrary communication through a serial port.
* [**Sound Mixer Ex**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SoundMixerEx) - This plugin allows you to set virtually any control available on your soundcard.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=748)
* [**Speech**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Speech) - Uses the Text-To-Speech service of the Microsoft Speech API (SAPI).
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=6828)
* [**SunTracker**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SunTracker) - Triggers an event at sunset/sunrise and configurable dates & times.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=982)
* [**System Tray Menu**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SysTrayMenu) - Allows you to add custom menu entries to the tray menu of EventGhost.
* [**Task Monitor**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Task) - Generates events if an application starts, exits or gets switched into focus.
* [**Test Pattern**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TestPatterns) - Plugin to show some test patterns.
* [**Timer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Timer) - Triggers an event after an adjustable time and optionally repeats it after an interval.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=572)
* [**USB/RFID-Interface**](https://github.com/EventGhost/EventGhost/tree/master/plugins/USB-RFID) - Receives events from ELV USB/RFID-Interface.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1945)
* [**Webserver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Webserver) - Implements a small webserver, that you can use to generate events through HTML-pages.
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1663)

### Input Devices

* [**ASUS PSR-2000**](https://github.com/EventGhost/EventGhost/tree/master/plugins/AsusPsr2000) - A plugin for the ASUS PSR-2000 remote.
* [**ATI Remote Wonder II (WinUSB)**](https://github.com/EventGhost/EventGhost/tree/master/plugins/AtiRemoteWonder2WinUsb) - Plugin for the [ATI Remote Wonder II](http://ati.amd.com/products/remotewonder2/index.html) remote. 
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=915)
* [**Auvisio VRC-1100 Ro**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Auvisio) - Plugin for the Auvisio PC-Remote.
* [**BT8x8-based Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/BT8x8) - AverTvStudio remote, may work for other bt8x8 cards. Requires Dscaler to be installed.
* [**Conceptronic CLLRCMCE**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Conceptronic) - Plugin for the [Conceptronic Remote Control for Windows® Media Center](http://www.conceptronic.net/site/desktopdefault.aspx?tabindex=1&amp;tabid=242&amp;cid=40&amp;gid=4050&amp;pid=CLLRCMCE).
* [**Cyberlink Universal Remote Control**](https://github.com/EventGhost/EventGhost/tree/master/plugins/CyberlinkUniversalRemote) - Plugin for the CyberLink Universal Remote Control 
* [**ELV FS20 PCE**](https://github.com/EventGhost/EventGhost/tree/master/plugins/FS20PCE) -  Allows to receive events from FS20 remote controls
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1945) 
* [**EventPhone Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/EventPhone) - Plugin for the [EventPhone](http://www.melloware.com/products/eventphone) iPhone/Ipod Touch™ native application. 
* [**HID**](https://github.com/EventGhost/EventGhost/tree/master/plugins/HID) - Communication with devices that follow the Human Interface Device (HID) standard.
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?t=571)
* [**Hauppauge IR**](https://github.com/EventGhost/EventGhost/tree/master/plugins/HauppaugeIR) - Hardware plugin for the [Hauppauge IR Control](http://www.hauppauge.com/), delivered with several Hauppauge TV cards
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=821)
* [**Home Electronics Tira**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Tira) - Hardware plugin for the [Home Electronics Tira](http://www.home-electro.com/) transceiver.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=569)
* [**IgorPlug USB**](https://github.com/EventGhost/EventGhost/tree/master/plugins/IgorPlugUSB) - Plugin for [http://www.cesko.host.sk/](Igor Cesko’s USB IR) receiver.
* [**Joystick**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Joystick) - Use joysticks and gamepads as input devices for EventGhost.
* [**Keene IR Anywhere**](https://github.com/EventGhost/EventGhost/tree/master/plugins/KIRA) - plugin for the [Keene Electronics IR Anywhere](http://www.keene.co.uk/keene-ir-anywhere-ir-over-ip-modules-pair.html) tranceiver
* [**Keyboard**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Keyboard) - This plugin generates events on keypresses (hotkeys).
* [**LIRC Client**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Lirc) - Plugin for sending and receiving LIRC eventstrings. Generates EventGhost events based on data received from the LIRC-server.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=219)
* [**Logitech UltraX Media Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/LogitechUltraX) - Plugin for the Logitech UltraX Media Remote.
* [**Microsoft MCE Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MceRemote) - Plugin for the Microsoft MCE remote.
* [**Microsoft MCE Remote (Vista+)**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MceRemote_Vista) - Plugin for the Microsoft MCE remote. Requires installation of AlternateMceIrService.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=2&t=1789)
* [**PC Remote Controller**](https://github.com/EventGhost/EventGhost/tree/master/plugins/PC Remote Controller) - Plugin for the PC Remote Controller.
* [**PHX01RN**](https://github.com/EventGhost/EventGhost/tree/master/plugins/PHX01RN) - Plugin for the PHX01RN USB Remote
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=5927)
* [**PlayStation 3 Bluetooth Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/PS3) - Hardware plugin for the PS3 Bluetooth Remote (based on the HID code of Bartman)
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=640)
* [**Sidewinder Game Voice**](https://github.com/EventGhost/EventGhost/tree/master/plugins/GameVoice) - Allows communication with the Microsoft Sidewinder Game Voice, based on the Generic Human Interface Device (HID) plugin.
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?t=571)
* [**Speed-Link SL6399 Media Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Speedlink6399) - Plugin for the Speed-Link Media Remote Control (SL-6399)
* [**Streamzap PC Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Streamzap) - Hardware plugin for the [Streamzap PC Remote](http://www.streamzap.com/products/pcremote/).
* [**TechniSat USB IR Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TechniSatUsb) - Plugin for the TechniSat USB IR Receiver
* [**TechnoTrend IR Devices (BDA)**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TechnoTrendIrBda) - Hardware plugin for the [TechnoTrend USB Infrared Receiver](http://www.technotrend.com/2789/USB_Infrared_Receiver.html) delivered with TechnoTrend TV cards.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2275)
* [**TechnoTrend USB IR Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TechnoTrendIr) - Hardware plugin for [TechnoTrend USB Infrared Receiver](http://www.technotrend.com/2789/USB_Infrared_Receiver.html).
* [**Terratec USB Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TerratecUsb) - Plugin for the Terratec USB Remote 
* [**UIR / Irman**](https://github.com/EventGhost/EventGhost/tree/master/plugins/UIR) - Hardware plugin for the [Universal Infrared Receiver V1 (UIR)](http://fly.cc.fer.hr/~mozgic/UIR/) and the [Evation.com Irman](http://www.evation.com/irman/index.html) device.
* [**UIRT2**](https://github.com/EventGhost/EventGhost/tree/master/plugins/UIRT2) - Hardware plugin for the [Universal InfraRed Transceiver V2](http://www.fukushima.us/UIRT2/).
* [**USB-UIRT**](https://github.com/EventGhost/EventGhost/tree/master/plugins/USB-UIRT) - Hardware plugin for the [USB-UIRT](http://www.usbuirt.com/) tranceiver.
* [**X10 Remote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/X10) - Hardware plugin for X10 compatible RF remotes.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=1589)
* [**XBCDRC**](https://github.com/EventGhost/EventGhost/tree/master/plugins/XBCDRC) - Xbox remote control plugin, based on the Generic Human Interface Device (HID) plugin.
* [**YARD**](https://github.com/EventGhost/EventGhost/tree/master/plugins/YARD) - Hardware plugin for the [Y.A.R.D. IR-transceiver](http://eldo.gotdns.com/yard/) from Andre Weber.

### Software Control

* [**Billy Player**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Billy) - Adds actions to control the [Billy](http://www.sheepfriends.com/?page=billy) audio player.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=537)
* [**BSPlayer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/BSPlayer) - Adds support functions to control BSPlayer.
[(Forum)](http://www.eventghost.net/forum/)
* [**Cyberlink PowerDVD**](https://github.com/EventGhost/EventGhost/tree/master/plugins/PowerDVD) - Adds actions to control CyberLink PowerDVD 7 and 8.
* [**DScaler4**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DScaler4) - Adds support functions for [DScaler 4](http://deinterlace.sourceforge.net/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=807)
* [**DVBDream**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DVBDream) - Adds actions to control [DVB Dream](http://www.dvbdream.org/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=612)
* [**DVBViewer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DVBViewer) - Adds support functions to control [DVBViewer Pro/GE and DVBViewerService](http://www.dvbviewer.com/) and returns events. 
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1564)
* [**ffdshow**](https://github.com/EventGhost/EventGhost/tree/master/plugins/ffdshow) - Adds actions to control the [ffdshow DirectShow filter](http://ffdshow-tryout.sourceforge.net/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=613)
* [**Foobar2000**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Foobar2000) - Adds actions to control the [Foobar2000](http://www.foobar2000.net/) audio player. For v1.0 you need [foosion’s Run Command plugin](http://foosion.foobar2000.net/components/?id=runcmd).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=695)
* [**GOMPlayer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/GOMPlayer) - Adds support functions to control [GOM Player](http://www.gomlab.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=854)
* [**IrfanView**](https://github.com/EventGhost/EventGhost/tree/master/plugins/IrfanView) - Adds actions to control [IrfanView](http://www.irfanview.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=579)
* [**MCE**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MCE) - Adds actions to control Windows Media Center.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1838)
* [**Media Player Classic**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MediaPlayerClassic) - Adds actions to control [Media Player Classic](http://sourceforge.net/projects/guliverkli/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=694)
* [**MediaMonkey**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MediaMonkey) - Adds support functions to control [MediaMonkey](http://www.mediamonkey.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=563)
* [**MediaPortal**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MediaPortal) - Adds actions to control [MediaPortal](http://www.team-mediaportal.com/).
* [**Meedio**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Meedio) - Adds actions to control [Meedio](http://www.meedio.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=260)
* [**MyTheatre**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MyTheatre) - Adds actions to control the [MyTheatre](http://www.dvbcore.com/) multimedia application.
* [**RadioSure**](https://github.com/EventGhost/EventGhost/tree/master/plugins/RadioSure) - Adds actions to control the [Radio?Sure!](http://www.radiosure.com/)
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2359)
* [**SageTV**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SageTV) - Adds actions to control the [SageTV Media Center](http://www.sagetv.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=795)
* [**Sceneo TVcentral**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TVcentral) - Adds actions to control [Sceneo TVcentral](http://sceneo.buhl.de/).
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?t=917)
* [**Screamer Radio**](https://github.com/EventGhost/EventGhost/tree/master/plugins/ScreamerRadio) - Adds actions to control the [Screamer](http://www.screamer-radio.com/) radio. 
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=840)
* [**SplashLite**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SplashLite) - Adds actions to control the [Splash Lite - next generation player](http://www.mirillis.com/splash.html). 
* [**TheaterTek**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TheaterTek) - Adds actions to control [TheaterTek](http://www.theatertek.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=559)
* [**VLC Media Player**](https://github.com/EventGhost/EventGhost/tree/master/plugins/VLC) - Adds actions to control the [VLC media player](http://www.videolan.org/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=693)
* [**Weather**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Weather) - Uses the [Google web service](http://code.google.com/p/python-weather-api/) to retrieve current and forecasted weather information.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1996)
* [**Winamp**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Winamp) - Adds actions to control [Winamp](http://www.winamp.com/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=201)
* [**Windows Media Player**](https://github.com/EventGhost/EventGhost/tree/master/plugins/WMPlayer) - Adds actions to control the [Windows Media Player](http://www.microsoft.com/windows/windowsmedia/).
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=284)
* [**XBMC Event Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/XBMCEventReceiver) - Receives events from XBMC Host UDP Broadcasts.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=10&t=2140)
* [**XBMC2**](https://github.com/EventGhost/EventGhost/tree/master/plugins/XBMCRepeat) - Adds actions buttons to control [XBMC](http://www.xbmc.org/)
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=10&t=1562)
* [**ZoomPlayer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/ZoomPlayer) - Adds actions to control the famous [Zoom Player](http://www.inmatrix.com/).
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?t=3498)

### Hardware Control

* [**Barco CRT Projector**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Barco) - Controls Barco CRT projectors via RS232.
* [**CambridgeAudio Amps Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/CambridgeAudioSerial) - Control Cambridge Audio Amps via RS232
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1990)
* [**CM11A**](https://github.com/EventGhost/EventGhost/tree/master/plugins/CM11A) - Control a CM11A device via the serial interface
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1235)
* [**DBox2**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DBox2) - Control your d-box2 set-top box over Ethernet.
* [**Denon AV Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/DenonSerial) - Control Denon A/V Amps/Receivers via RS232
* [**ELV FS20 PCS**](https://github.com/EventGhost/EventGhost/tree/master/plugins/FS20PCS) - Allows to send commands to FS20 receivers
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=2147)
* [**FHZ 1000 PC**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Fhz1000Pc) - FHZ 1000 PC
* [**Homeseer**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Homeseer) - Homeseer plugin. More info on [http://smart-living.geoblog.be/](http://smart-living.geoblog.be/)
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=10&t=2692)
* [**JVC DILA Projector**](https://github.com/EventGhost/EventGhost/tree/master/plugins/JvcDlaSerial) -This plug in is for controlling JVC DILA projectors via RS-232 
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=650)
* [**JVC HD-1 Projector**](https://github.com/EventGhost/EventGhost/tree/master/plugins/JVCHD1Serial) - This plugin is for controlling an JVC HD-1 projector via RS-232
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=650)
* [**Marantz AV Receiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/MarantzSerial) - This plugin allows you to control your [Marantz](http://www.marantz.com/) SR-series receiver through it’s serial port.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=747)
* [**Onkyo AV Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Onkyo) - Control Onkyo A/V Receivers via RS232
* [**Onkyo ISCP**](https://github.com/EventGhost/EventGhost/tree/master/plugins/OnkyoISCP) - Controls any Onkyo Receiver which supports the ISCP protocol.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=10&t=2964)
* [**Optoma H79 Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/H79Serial) - Control an Optoma H79 projector via RS232
* [**RFXcom_xPL**](https://github.com/EventGhost/EventGhost/tree/master/plugins/RFXcom_xPL) - Sends and receives RFXCOM messages using xPLRFX from xPL Monkey.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2077)
* [**SamsungTV**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SamsungTV) - Control Samsung TV via RS232
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=2059)
* [**TellStick**](https://github.com/EventGhost/EventGhost/tree/master/plugins/TellStick) - Plugin to control TellStick devices.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=455)
* [**xPL**](https://github.com/EventGhost/EventGhost/tree/master/plugins/xPL) - Send and receive xPL messages.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=1119)
* [**Yamaha RX-V1000 Serial**](https://github.com/EventGhost/EventGhost/tree/master/plugins/YamahaSerial) - Control Yamaha RX-V1000 receivers using RS232.
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?t=123)

### Not included anymore - But still available in the repository

##### _other_
* [**E-mail**](https://github.com/EventGhost/EventGhost/tree/master/plugins/E-mail) - Adds E-mail actions.
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1168)
* [**RawInput**](https://github.com/EventGhost/EventGhost/tree/master/plugins/RawInput) - 
* [**Test**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Test) - This plugin does nothing useful for end-users. It's purpose is to show developers some tricks in EventGhost.

##### _remote_
* [**Advanced IR-Transceiver**](https://github.com/EventGhost/EventGhost/tree/master/plugins/AIRT) - Hardware plugin for the "Advanced IR-Transceiver". 
* [**IgorPlugUDP**](https://github.com/EventGhost/EventGhost/tree/master/plugins/IgorPlugUDP) - Plugin for [http://www.cesko.host.sk/](Igor Cesko’s UDP IR) receiver.
* [**SmallPcRemote**](https://github.com/EventGhost/EventGhost/tree/master/plugins/SmallPcRemote) - Plugin for some small no-name USB-PC-Remote from China.
* [**WinUSB Test**](https://github.com/EventGhost/EventGhost/tree/master/plugins/WinUsbTest) - Plugin for the Auvisio PC-Remote.

##### _program_
* [**OOo_Impress**](https://github.com/EventGhost/EventGhost/tree/master/plugins/OOo_Impress) - Adds actions to control [Appache OpenOffice Impress](http://www.openoffice.org/product/impress.html) or [LibreOffice Impress](https://www.libreoffice.org/features/impress/)
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=1052)
* [**Phoner**](https://github.com/EventGhost/EventGhost/tree/master/plugins/Phoner) - Adds support functions to control [Phoner](http://www.phoner.de/index_en.htm)
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?f=9&t=2170)

##### _external_
* [**Harman Kardon Serial Control**](https://github.com/EventGhost/EventGhost/tree/master/plugins/HarmanKardon) - Allows control of a Harman Kardon AVR4xx/6xx series receiver through a serial port. 
[(Forum)](http://www.eventghost.org/forum/viewtopic.php?t=447)



## Third-Party plugins

### General Plugins

* [**AudioEndpoint**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6213) - [(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6213)
* [**IntelliSpeech**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6315) -
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6315)
* [**SMTPd**](https://github.com/techoguy/EG-SMTPd-Plugin) - an EG mail server to create events from alert emails
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=7833)
* [**SSH**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6021) - [(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6021)

### Input Devices

### Software Control

* [**AIMP_2**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=5962) - Control your AIMP media player
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=5962)
* [**Sonos**](https://github.com/techoguy/Full-SONOS-Control-For-EventGhost) - Control your SONOS players
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6078)


### Hardware Control

* [**MiCasaVerde Vera UI5, UI6, UI7**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=8090) - 
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=8090)
* [**Philips Hue**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6770) - Control Philips Hue via the Hue Bridge - 
[(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6770)
* [**Pioneer_AV_NET**](http://www.eventghost.net/forum/viewtopic.php?f=10&t=3836) - [(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=10&t=3836)
* [**Webserver - Z-Way**](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6867) - [(Forum)](http://www.eventghost.net/forum/viewtopic.php?f=9&t=6867)
