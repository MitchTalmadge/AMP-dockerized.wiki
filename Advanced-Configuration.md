# Custom Scripts

Scripts are useful for running your own commands at certain times in the container's lifecycle. For example, you could install extra dependencies for a game server on startup.

To get started, make a directory inside your `/home/amp/` volume called `scripts`, so that they end up at `/home/amp/scripts`.

Currently, only the Startup script is supported, but if you can think of more script use-cases, please let me know. I am happy to add more scripting support.

## Startup Script
Place a file named `startup.sh` into the `scripts` directory, and it will be run on container startup.

**Example: Installing extra packages**
```sh
echo "Downloading dependencies for the Valheim Plus Mod..."
apt-get update && \
apt-get install -y \
        libc6 \
        libc6-dev
```

# HTTPS / SSL / TLS

Please take a look at [CubeCoder's official guide for HTTPS setup](https://discourse.cubecoders.com/t/setting-up-secure-http-https-with-amp/2305).

Personally, I just used [CloudFlare's free SSL feature](https://www.cloudflare.com/application-services/products/ssl/), but this is really an advanced topic that depends heavily on your setup.

# Modules

AMP operates as a series of instances which each use their own module that describes how the game installs, runs, etc. 

By default, AMP installs the `ADS` module in the main instance, which is effectively a dashboard for creating other instances. 

If you only want to run one specific game server, you have the option to run a different module than `ADS`. For example, you could run the `Minecraft` module, and when you log into AMP, you'll be immediately at the dashboard of your Minecraft server. You will not be able to create other game servers if you do this.

| Environment Variable         | Description                                                                                                                                         | Default Value |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| `AMP_MODULE` | Which Module to use for the Main instance created by this image (note: changing this value will have no effect after the Main instance is created). | `ADS`         |

To run multiple game servers under this image, use the default value of `ADS` (Application Deployment Service) which allows you to create various modules from the web UI.

To be clear, this Docker image creates ONE instance by default. If you want to create more, use `ADS` as the first instance, and create the rest with the web UI. Otherwise, you can pick any other module from the list.

These days, most game servers use the `Generic` module. [For more info see the game compatibility page.](https://discourse.cubecoders.com/t/supported-applications-compatibility/1828)

Here are the accepted values for the `MODULE` variable:

| Module Name | Description                                                                                                   |
|-------------|---------------------------------------------------------------------------------------------------------------|
| `ADS`       | Application Deployment Service. Used to manage multiple modules. Need multiple game servers? Pick this.       |
| `FiveM`     |                                                                                                               |
| `Generic`   | This module is like a "blank slate." You will need a [Generic module template](https://github.com/CubeCoders/AMP/wiki/Configuring-the-'Generic'-AMP-module) to use this.     |
| `McMyAdmin` | If you have a McMyAdmin Licence, this will be picked for you no matter what. It is equivalent to `Minecraft`. |
| `Minecraft` | Java edition only. Bedrock uses Generic.                                               |
| `Rust`      |                                                                                                               |
| `srcds`     | Valve's Source Engine. [List of games using srcds](https://github.com/CubeCoders/AMP/wiki/Supported-Applications-Compatibility#applications-running-under-the-srcds-module)                                                                    |

# Release Streams / Beta / Nightly Builds

| Environment Variable | Description                                                                                        | Default Value |
|----------------------|----------------------------------------------------------------------------------------------------|---------------|
| `AMP_RELEASE_STREAM` | Valid values are `Mainline` or `Development` | `Mainline`    |
