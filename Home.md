# TechnicSolder
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Latest Stable Version](https://img.shields.io/badge/dynamic/json.svg?label=Latest%20Stable%20Version&url=https%3A%2F%2Fraw.githubusercontent.com%2FTheGameSpider%2FTechnicSolder%2Fmaster%2Fapi%2Fversion.json&query=version&colorB=brightgreen)
![Latest Dev Version](https://img.shields.io/badge/dynamic/json.svg?label=Latest%20Dev%20Version&url=https%3A%2F%2Fraw.githubusercontent.com%2FTheGameSpider%2FTechnicSolder%2FDev%2Fapi%2Fversion.json&query=version&colorB=orange)

>TechnicSolder is an API that sits between a modpack repository and the Technic Launcher. It allows you to easily manage multiple modpacks in one single location.

>Using Solder also means your packs will download each mod individually. This means the launcher can check MD5's against each version of a mod and if it hasn't changed, use the cached version of the mod instead. What does this mean? Small incremental updates to your modpack doesn't mean redownloading the whole thing every time!

>Solder also interfaces with the Technic Platform using an API key you can generate through your account there. When Solder has this key it can directly interact with your Platform account. When creating new modpacks you will be able to import any packs you have registered in your Solder install. It will also create detailed mod lists on your Platform page! (assuming you have the respective data filled out in Solder) Neat huh?

-- Technic

TechnicSolder was originaly developed by Technic using the Laravel Framework. However, the application is difficult to install and use. Technic Solder - Solder.cf by TheGameSpider runs on pure PHP with zip and MySQL extensions and it's very easy to use. To install, you just need to install zip extension, setup MySQL database and download Solder to your server (No composer needed). And the usage is even easier! Just Drag n' Drop your mods.

# Documentation
1. [Detailed Installation](https://github.com/TheGameSpider/TechnicSolder/wiki/Detailed-installation)
3. [Database migration](https://github.com/TheGameSpider/TechnicSolder/wiki/Database-migration)
4. [Installing forge (or other mod loader)](https://github.com/TheGameSpider/TechnicSolder/wiki/Installing-forge-(or-other-mod-loader))
5. [Modpack creation (Instant modpack)](https://github.com/TheGameSpider/TechnicSolder/wiki/Modpack-creation-(Instant-modpack))
6. [Mod management](https://github.com/TheGameSpider/TechnicSolder/wiki/Mod-management)
7. [Custom Files Management](https://github.com/TheGameSpider/TechnicSolder/wiki/Custom-Files-Management)
8. [Modpack creation and management](https://github.com/TheGameSpider/TechnicSolder/wiki/Modpack-creation-and-management)
9. [Clients](https://github.com/TheGameSpider/TechnicSolder/wiki/Clients)
10. [Users](https://github.com/TheGameSpider/TechnicSolder/wiki/Users)