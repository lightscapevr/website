# Requirements

Windows:

* a VR headset: HTC Vive/Vive Pro (see below), Valve Index, Oculus Rift/Rift S,
  Meta Quest Link, Meta Quest (2, 3 or Pro), or Pico Neo 3.
  Windows Mixed Realities headsets work, but they are not officially supported.
  Meta Quest 1 requires an older version of VR Sketch (or using Meta Quest Link).
  A version that <a href="https://forum.vrsketch.eu/t/steam-frame-installation/830/19">runs on the Steam Frame</a> is available but again not officially supported at this point.
* VR controllers: they usually come with the headset, but Vive/Index headsets support mixing controllers (which should work) and using non-standard ones (which are not supported).
* Software: SketchUp 2017 to 2026 are currently supported. (We are considering adding a standalone version that works without SketchUp. SketchUp 2017 Make is free; see our <a href="faqs.html">FAQ</a> about SketchUp 2017. Sketchup 2024 or later requires VR Sketch 21 or later.)

Mac:

* Meta Quest 2, 3 or Pro, or Pico Neo 3.  (OS X and tethered VR headsets are not working well together in general.)
* SketchUp 2017 to 2026.  (Sketchup 2017-2019 are not well tested and use an experimental mode for editing components. Sketchup 2024 or later requires VR Sketch 21 or later.)

*See our separate documentation pages <a href="docs-getting-started-quest.html">for the Meta Quest</a> or
<a href="docs-getting-started-piconeo.html">for the Pico Neo 3</a> headsets.*

<i>
<dl>
  <dt>Vive Pro error: Plugins: failed to load (...) XRSDKOpenVR.dll (...)
  </dt>
  <dd>
If you are seeing the message above with a Vive Pro (in red in the main
VR Sketch window), then you have an issue with your SteamVR
installation.  Try to uninstall SteamVR completely, as well as all
Vive-specific programs (like "VIVE Console for SteamVR" and any other
"VIVE" programs).  Then try to install only SteamVR (at some point it
more or less required you to install Steam first; I'm not sure about the
current situation).  Then try VR Sketch again.
</dd>
</dl>
</i>

<br><br>

# Downloading and installing

You can either download and automatically install the VR Sketch plugin from inside SketchUp or manually download it.

### Manual download
To get the latest version directly from our web site, <a href="https://vrsketch.eu/downloads.html">go to this page.</a>

### Download and installing from inside SketchUp.
  1. Open SketchUp
  2. In the top menu bar click "Window" then click "Extension Warehouse" from the drop-down list. This should open a new Extension Warehouse window.
  <img class="img-fluid shadow my-3" src="./img/docs/window-drop-down-menu.png" alt="Window drop down menu"> 
  3. In the search bar at the top, search for "vr sketch" or just "vr". 
  <img class="img-fluid shadow my-3" src="./img/docs/warehouse.png" alt="Extension Warehouse"> 
  4. From the search results select "**VR Sketch** by *Maciej F.*". 
  <img class="img-fluid shadow my-3" src="./img/docs/search.png" alt="Select 'VR Sketch'"> 
  5. Click the red "Download" button in the top right. 
  <img class="img-fluid shadow my-3" src="./img/docs/found.png" alt="Click download"> 
  6. If requested, sign in with your username and password, or follow their prompts to register first.
  7. Then click the red "Install" button in the top right.
  8. SketchUp will ask permission to install the extension. Select "Yes". (VR Sketch only requires access to your filesystem for (1) accessing SteamVR and the Vive; (2)writing some temporary files to improve performance)
  9. Wait for SketchUp to download and install the extension.

### Downloading from the web and installing manually.
  1. You can download the SketchUp extension from the [Extension Warehouse](https://extensions.sketchup.com/en/content/lightscape-vr-designer "Extension Warehouse"). 
  2. Click the red "Download" button. 
  <img class="img-fluid shadow my-3" src="./img/docs/browser.png" alt="Click download"> 
  3. If requested, sign in with your username and password.Then click the "Download" button again.
  4. Select where your download will be saved to.
  5. Open SketchUp.
  6. In the top menu bar click "Window" then click "Extension Manager" from the drop-down list. This should open a new Extension Warehouse window. 
  7. Click the red "Install Extension" button in the bottom left. 
  8. In the new window, navigate to where you downloaded the extension file (baroquesoftware_vrsketch_v1.0.0.rbz), then click "OK" (your version number might be different.
  9. SketchUp will ask permission to install the extension. Select "Yes". (VR Sketch only requires access to your filesystem for (1) accessing SteamVR and the Vive; (2)writing some temporary files to improve performance)
  10. Wait for SketchUp to download and install the extension.

# Starting VR Sketch

* With SketchUp open, in the top menu bar, click "Extensions" then click "VR Sketch" and then click "Send to VR". This will sends your currently-opened SketchUp model to the VR headset. 
<img class="img-fluid shadow my-3" src="./img/docs/menu-vr.png" alt="Click 'Send to VR'"> 
* If you have used VR Sketch before the icon tray may be visible. You can also click on the first icon **Send to VR and teleport tool** to send your currently-opened SketchUp model to the VR headset. 
