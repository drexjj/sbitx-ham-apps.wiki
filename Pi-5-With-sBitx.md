There are some changes from the Pi 4 to the Pi 5 that builders need to be aware of.

1. The Pi 5 draws more current than the Pi 4, so a 5 amp regulator needs to be purchased and voltage set to 5.3v. The appropriate regulator board can be purchased from [HERE](https://www.amazon.com/gp/product/B07P663XJV?th=1). **The Pi 5 will not boot if you don't have the proper regulator installed**. You can run **vcgencmd pmic_read_adc** from terminal to check for under-voltage warnings.
2. The display connector on the Pi 5 is a 22 pin FPC connector VS the Pi 4 15 pin connector. The appropriate display cable needs to be purchased for us with the official, 7 inch Raspberry Pi display. The appropriate cable is seen [HERE](https://www.raspberrypi.com/products/display-cable/?variant=display-cable-std-mini-500)
3. The Pi 5 creates a lot more heat! You will need an active cooling solution inside the radio to keep the Pi at a reasonable temperature.
4. The display driver used on the Pi 5 is different from the Pi 4. The display driver needs to be changed to KMS instead of FKMS. This is located in boot/firmware/config.txt
    ```console
    # Enable DRM VC4 V3D driver
    dtoverlay=vc4-kms-v3d,noaudio
    ```
5. The side panel of the V2 and V3 case will need to be modified to fit the layout of the Pi 5.

More information will be provided during testing phase.