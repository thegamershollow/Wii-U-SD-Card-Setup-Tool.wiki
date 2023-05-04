## About

The Wii U SD Card Setup Tool, is a python based tool that streamlines the process of homebrewing a Wii U console. This tool does not tell you how to jailbreak your Wii U, a guide on how to do that can be found [HERE](https://thegamershollow.github.io/).

The latest version of the tool can be found [HERE](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/releases/latest)

If you have any suggestions / feedback for this tool open an issue [HERE](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/issues)

## How To Use

### The First Run
When you first run the program you will be greeted with a screen that asks you to input the path of you SD card

<img width="445" alt="Screenshot 2023-05-04 at 4 28 22 PM" src="https://user-images.githubusercontent.com/125901017/236266497-dd067f55-ce89-4c26-be3b-4f370109f32a.png">

to specify the path of you sd card drag the sd card from your file manager into the terminal/command prompt window. you should see something like this:  

```console
'/Volumes/HACK'
```
(**NOTE** this is what it would look like on Mac OS, but it should look similar to this on other operating systems) 

### The Options

There are 4 main functions of this tool.

- [🔗](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/wiki/Wii-U-SD-Card-Setup-Tool-Wiki#the-base-file-downloader) The Base File Downloader
- [🔗](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/wiki/Wii-U-SD-Card-Setup-Tool-Wiki#the-wii-u-homebrew-app-downloader) The Wii U Homebrew App Downloader
- [🔗](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/wiki/Wii-U-SD-Card-Setup-Tool-Wiki#the-vwii-virtual-wii-mod-file-downloader) The vWii (Virtual Wii) Mod File Downloader
- [🔗](https://github.com/thegamershollow/Wii-U-SD-Card-Setup-Tool/wiki/Wii-U-SD-Card-Setup-Tool-Wiki#the-vwii-homebrew-app-downloader) The vWii Homebrew App Downloader

When you run the program (assuming youve already ran it once) it should look something like this:

<img width="610" alt="Screenshot 2023-05-04 at 4 40 17 PM" src="https://user-images.githubusercontent.com/125901017/236269660-05c3b811-48f0-42d6-af37-133b00adbc62.png">

To select an option type the number corresponding to the option you want to select.

For more information on what each option does look below.

### The Base File Downloader

The base file downloader downloads all the base files needed for jailbreaking the console. It downloads the Aroma Environment which is a homebrew environment for the Wii U made by [Maschell](https://github.com/maschell). It downloads the Homebrew Appstore which is an open source appstore made by the [For the Users](https://github.com/fortheusers) Homebrew group. It downloads all the Aroma packages that are needed for jailbreaking the console. 

More information on the Aroma Environment can be found [HERE](https://maschell.github.io/homebrew/2022/09/05/aroma.html), and more information on the homebrew appstore can be found [HERE](https://fortheusers.org/)

### The Wii U Homebrew App Downloader

The Wii U Homebrew app downloader downloads Wii U Homebrew apps from the [For the Users](https://github.com/fortheusers) appstore [api](https://github.com/fortheusers/libget/wiki/Overview-&-Glossary#repos) you can select multiple apps from the store and download them directly to your SD card, it will also tell the Homebrew Appstore app on your Wii U what apps you have downloaded/updated.

### The vWii (Virtual Wii) Mod File Downloader

The vWii Mod File Downloader downloads all the apps/tools needed for you to Homebrew the Virtual Wii.

### The vWii Homebrew App Downloader

The vWii Homebrew App Downloader downloads Wii Homebrew apps from the [Open Shop Channel](https://oscwii.org/) shop [api](https://docs.oscwii.org/api/) you can select multiple apps from the shop and download them directly to your sd card.

### Remove All Files From the Wii U SD Card
**NOTE** This option will not reformat an SD card to FAT32 you need to do that yourself.
This option just removes all the files on the SD card **It will not reformat the SD card as stated above**.

### Use a Different SD Card
This option allows you to change what SD card the tool will download/copy files to.


