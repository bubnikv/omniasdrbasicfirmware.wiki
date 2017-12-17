# How to install on Windows 7

1) Plug your Omnia into your USB socket and wait for the system to discover the new USB device and let it install all the drivers it could install. A USB sound card driver from Microsoft should be installed for your Omnia at this time.

2) Open the device manager. Your Omnia sould display as "Peaberry Radio" under "Sound controllers", a "Peaberry SDR" under "Other devices", and as "USB composite device" under "Universal Serial Bus controllers". Please make sure the names enumerated for your Omnia SDR hardware match those displayed on the following screenshot.

![Device manager before Zadig](https://user-images.githubusercontent.com/5830947/34083837-f476c4d2-e376-11e7-8963-5989b079aef7.png)

3) Install and run the zadig application http://zadig.akeo.ie/. You should be able to find the "Peaberry SDR (Inteface 0)" in zadig's combo box as shown on the following screenshot. Please make sure that your USB ID matches the one on the screenshot.

![Zadig before install](https://user-images.githubusercontent.com/5830947/34083843-149d9fec-e377-11e7-963e-9727f98b6e0f.png)

4) Select the "WinUSB" driver as the target driver to be installed for the "Peaberry SDR (Interface 0)" device and press "Install Driver". You may likely get a warning

![install warning](https://user-images.githubusercontent.com/5830947/34083850-2cca0fce-e377-11e7-8c9e-ff40bd0d0927.png)

Just press Install and with a bit of luck you will get a confirmation.

![confirmation](https://user-images.githubusercontent.com/5830947/34083853-3883c7d8-e377-11e7-99fc-377ca50802c9.png)

and the zadig application will show the WinUSB driver as the currently installed for the "Peaberry SDR (Interface 0)" device.

![zadig confirmation](https://user-images.githubusercontent.com/5830947/34083861-4bf33f42-e377-11e7-91ef-b4d5e19d9521.png)

5) Open the device manager and confirm that the Peaberry SDR (Interface 0) pops up under "Universal Serial Bus devices".

![devmgr installed](https://user-images.githubusercontent.com/5830947/34083872-85c0f1c4-e377-11e7-8c54-404a44b12a7d.png)

6) Install the latest version of http://hdsdr.de/

7) Download the latest ExtIO package for the Omnia SDR by OK1IAK from https://github.com/bubnikv/ExtIO_Omnia/releases, extract and copy ExtIO_Omnia.dll and libusb-1.0.dll into the HDSDR installation directory, which is usually "C:\Program Files\HDSDR" or "C:\Program Files (x86)\HDSDR". The HDSDR install directory should now contain the following files:

![HDSDR dir](https://user-images.githubusercontent.com/5830947/34083883-be4b87f2-e377-11e7-9da9-b5b1ec9e7339.png)

8) Start HDSDR, set the local frequency, switch to CW and start transmitting. Warning, there is a bug, you need to switch the Iambic mode before the Iambic mode gets set for the first time.

![HDSDR running](https://user-images.githubusercontent.com/5830947/34083895-f81dd07a-e377-11e7-8502-c5dbe18a8437.png)