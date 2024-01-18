---

# Customizing Your Yocto Image

## Introduction
Welcome to our comprehensive guide on customizing the Yocto image. This platform is designed for high flexibility and adaptability, catering to a wide range of specific requirements. In this document, we will guide you through the process of adding your own layer to our standard Board Support Package (BSP). This addition is crucial for integrating bespoke features and functionalities, ensuring they align perfectly with your project's unique goals and objectives.

## Prerequisites
Before starting this customization journey, ensure you have:
- A fundamental understanding of the Yocto Project and its layering system.
- A Yocto Project environment set up and configured according to the official Yocto Project documentation.
- Access to our standard BSP for baseline integration.

## Adding Your Custom Layer
Follow these steps to integrate your custom layer into the Yocto build:

1. **Creating Your Layer:**
   - In the Yocto Project directory, run:
     ```bash
     bitbake-layers create-layer path/to/your-layer
     ```
   - Replace `path/to/your-layer` with the desired directory path for your new layer.
   - This command creates a new layer directory with essential configuration files.

2. **Incorporating Your Layer into the Build:**
   - Add your layer to the build process:
     ```bash
     bitbake-layers add-layer path/to/your-layer
     ```
   - This step registers your layer in the `bblayers.conf` file, acknowledging its role in the build configuration.

3. **Layer Customization:**
   - Your layer directory is now set for customization. You can introduce new recipes, append files, and modify configurations as needed.
   - Use recipes to add new packages or modify existing ones.
   - Use `.bbappend` files for extending or altering the functionalities of existing recipes.

4. **Building Your Customized Image:**
   - Compile your image after customization:
     ```bash
     bitbake your-image-name
     ```
   - Replace `your-image-name` with the name of your customized image.

## Configuring an Automatic Build for Your Layer
### Requirements
- Set up a Manifest repository.
- Create a Meta Layer repository.

### Setting Up Your Meta Layer Repository
- On GitHub, create a new repository, ensuring it's publicly visible.
- For example: `https://github.com/YourUsername/meta-mylayer`

Next, clone your repository locally:

```bash
git clone https://github.com/YourUsername/meta-mylayer
```

Create a `tools` directory to contain a script for initializing your project's bblayers file, which will reference all layers in your Yocto Project directory:

```bash
mkdir tools
touch tools/mylayer-setup-release.sh
```

Refer to our script for guidance and modify it to include your layer. In the `echo` chain, add your layer's line, omitting the `+` sign in your script:

```patch
# [Existing echo statements]
+ echo "BBLAYERS += \"\${BSPDIR}/sources/meta-mylayer\"" >> $BUILD_DIR/conf/bblayers.conf
# [Additional echo statements if any]
```


```patch

echo "BBLAYERS += \"\${BSPDIR}/sources/meta-nxp-demo-experience\"" >> $BUILD_DIR/conf/bblayers.conf
echo "BBLAYERS += \"\${BSPDIR}/sources/meta-qt6\"" >> $BUILD_DIR/conf/bblayers.conf
echo "BBLAYERS += \"\${BSPDIR}/sources/meta-python2\"" >> $BUILD_DIR/conf/bblayers.conf
echo "BBLAYERS += \"\${BSPDIR}/sources/meta-security/meta-tpm\"" >> $BUILD_DIR/conf/bblayers.conf
echo "BBLAYERS += \"\${BSPDIR}/sources/meta-winsys\"" >> $BUILD_DIR/conf/bblayers.conf
+ echo "BBLAYERS += \"\${BSPDIR}/sources/meta-mylayer\"" >> $BUILD_DIR/conf/bblayers.conf

if [ -d ../sources/meta-ivi ]; then
    echo -e "\n## Genivi layers" >> $BUILD_DIR/conf/bblayers.conf
    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-gplv2\"" >> $BUILD_DIR/conf/bblayers.conf
    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-ivi/meta-ivi\"" >> $BUILD_DIR/conf/bblayers.conf
    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-ivi/meta-ivi-bsp\"" >> $BUILD_DIR/conf/bblayers.conf
    echo "BBLAYERS += \"\${BSPDIR}/sources/meta-ivi/meta-ivi-test\"" >> $BUILD_DIR/conf/bblayers.conf

```

Create a `conf` directory and a file named `layer.conf` within it. This file informs Bitbake about the contents of your meta layer:

```bash
mkdir conf
touch conf/layer.conf
```

Include the following in `conf/layer.conf`:

```python
# Configuration details for the layer
BBPATH .= ":${LAYERDIR}"
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "mylayer"
BBFILE_PATTERN_mylayer:= "^${LAYERDIR}"
BBFILE_PRIORITY_mylayer = "11"
LAYERSERIES_COMPAT_mylayer = "kirkstone"
```

Next, add a recipe to create a custom image based on the WinSystems BSP image:

```bash
mkdir -p recipes-mylayer/images
touch recipes-mylayer/images/my-custom-image.bb
```

In `recipes-mylayer/images/my-custom-image.bb`, add the following:

```python
DESCRIPTION = "My Layer Description"
LICENSE = "MIT"

require recipes-winsys/images/winsys-image-demo.bb

CORE_IMAGE_EXTRA_INSTALL += " \
	picocom \
"
```

### Establishing Your Manifest Repository
- Fork our Manifest from GitHub for easier updates: `https://github.com/WinSystems/c444-manifest/tree/5.15`
- Ensure to clone all branches, not just the main one.

### Integrating Your Meta Layer with Your Manifest
- Edit the XML Manifest file (e.g., `itx-p-c444_5.15.32.xml`) to include your meta layer.
- Copy the HTTPS link from your Meta Layer repo on GitHub, excluding `.git` and appending `/` at the end.
- Add this link to your XML file:

  ```xml
  <remote fetch="https://github.com/YourUsername/meta-mylayer/" name="mylayer"/>     
  ```

- Configure the XML to clone your Meta Layer repo to the correct path:

  ```xml
  <project remote="mylayer" name="meta-mylayer" path="sources/meta-mylayer" revision="branch_name">
    <linkfile src="tools/mylayer-setup-release.sh" dest="mylayer-setup-release.sh"/>
  </project>
  ```

## Installing the Repo Tool
Google's repo tool helps manage repositories defined in a manifest file:

```bash
mkdir ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

## Initializing the Build Directory
- Use `-m` for the XML file and `-b` for your manifest's branch:

```bash
cd ~/winYocto
repo init -u https://github.com/YourUsername/c444-manifest-mylayer.git -b main -m itx-p-c444_5.15.32.xml
repo sync
```

## Building Your Image
Set up your environment and start the build process:

```bash
MACHINE=imx8mq-itx-p-c444 DISTRO=c444-xwayland source mylayer-setup-release.sh -b build
bitbake -k my-custom-image
```

## Testing and Validation
- Thoroughly test the built image in your target environment.
- Ensure all custom features and configurations work as intended.

## Troubleshooting
- Ensure layer paths are correctly specified in `bblayers.conf`.
- Check for syntax errors in your recipes and append files.
- Refer to the Yocto Project documentation for common troubleshooting tips.

## Further Resources
- [Yocto Project Documentation](https://www.yoctoproject.org/docs/)
- [BitBake User Manual](https://www.yoctoproject.org/docs/latest/bitbake-user-manual/bitbake-user-manual.html)

---