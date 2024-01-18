# Customizing Your Yocto Image

## Introduction
Welcome to our comprehensive guide on customizing the Yocto image. Our platform is designed to be highly flexible and adaptable, catering to a wide range of specific requirements. This document will walk you through the process of adding your own layer to our standard Board Support Package (BSP). This addition is crucial for integrating bespoke features and functionalities that are in perfect alignment with your project's unique goals and objectives.

## Prerequisites
Before embarking on this customization journey, ensure you are equipped with:
- A fundamental understanding of the Yocto Project and its layering system.
- A properly set up Yocto Project environment, configured according to the official Yocto Project documentation.
- Access to our standard BSP for baseline integration.

## Adding Your Custom Layer
To integrate your custom layer into the Yocto build, follow these detailed steps:

1. **Creating Your Layer:**
   - In your Yocto Project directory, execute:
     ```bash
     bitbake-layers create-layer path/to/your-layer
     ```
   - Replace `path/to/your-layer` with the directory path where you wish to establish your new layer.
   - This command initializes a new layer directory, equipped with essential configuration files.

2. **Incorporating Your Layer into the Build:**
   - Implement your layer into the build process via:
     ```bash
     bitbake-layers add-layer path/to/your-layer
     ```
   - This action registers your layer in the `bblayers.conf` file, acknowledging its presence in the build configuration.

3. **Layer Customization:**
   - Your layer directory is now ready for customization. Here, you can introduce new recipes, append files, and tweak configurations as needed.
   - Utilize recipes for adding novel packages or altering existing ones.
   - Employ `.bbappend` files to modify or extend the functionalities of pre-existing recipes.

4. **Building Your Customized Image:**
   - Post-customization, compile your image with:
     ```bash
     bitbake your-image-name
     ```
   - Replace `your-image-name` with the designated name for your customized image.

## Configuring an Automatic Build for Your Layer
### Requirements
- Establish a Manifest repository.
- Create a Meta Layer repository.

### Setting Up Your Meta Layer Repository
- Navigate to GitHub and initiate a new repository, ensuring public visibility.
- Example: `https://github.com/YourUsername/meta-mylayer`

So these are the steps to create your own Meta Reposority.
Open a terminal and clone your Repository locally.

```bash
git clone https://github.com/YourUsername/meta-mylayer
```

We are going to create a `tools` directory which will contain a script to initialize your project's bblayers file.
Which will contain reference to all layer's present in your Yocto Project directory.

```
mkdir tools
touch tools/mylayer-setup-release.sh
```

You can grab out script for reference and add the following to add your layer.
https://github.com/WinSystems/meta-winsys/blob/master/tools/winsys-setup-release.sh

Add your layer in the `echo` chain as denoted by the line starting with the `+` sign. Exclude the `+` sign on your script.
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

Now create a directory called `conf`. In here we are going to create a file called `layer.conf`
This file makes bitbake aware of the files in your meta layer.

```bash
mkdir conf
touch conf/layer.conf
```
The file `conf/layer.conf` will contain the following text.

```python
# We have a conf and classes directory, add to BBPATH
BBPATH .= ":${LAYERDIR}"

# We have a packages directory, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"

BBFILE_COLLECTIONS += "mylayer"
BBFILE_PATTERN_mylayer:= "^${LAYERDIR}"
BBFILE_PRIORITY_mylayer = "11"
LAYERSERIES_COMPAT_mylayer = "kirkstone"
"
```

Now we are going to add a recipe to create a custom image based on the WinSystems BSP image.
```bash
mkdir recipes-mylayer
mkdir recipes-mylayer/images
touch recipes-mylayer/images/my-custom-image.bb
```
On the file recipes-mylayer/images/my-custom-image.bb we are going to add the following.

```python
DESCRIPTION = "My LAYER DESCRIPTION!"
LICENSE = "MIT"

require recipes-winsys/images/winsys-image-demo.bb

CORE_IMAGE_EXTRA_INSTALL += " \
	picocom \
"
```

This would be it for the setup of you custom layer. Now let's proceed with the build process and your Manifest file.

### Establishing Your Manifest Repository
- We advise forking our Manifest from GitHub, facilitating easier updates from our manifest repository: `https://github.com/WinSystems/c444-manifest/tree/5.15`
- When forking, opt to clone all branches, not just the main one.

### Integrating Your Meta Layer with Your Manifest
- Modify the XML Manifest file (e.g., `itx-p-c444_5.15.32.xml`) to include your meta layer.
- Copy the HTTPS link from your Meta Layer repo on GitHub, excluding `.git` and appending a `/` at the end.
- Integrate this link into your XML file as shown:
  ```xml
  <remote fetch="https://github.com/YourUsername/meta-mylayer/" name="mylayer"/>     
  ```
- Configure the XML to ensure your Meta Layer repo is cloned to the correct path:
  ```xml
  <project remote="mylayer" name="meta-mylayer" path="sources/meta-mylayer" revision="branch_name">
    <linkfile src="tools/mylayer-setup-release.sh" dest="mylayer-setup-release.sh"/>
  </project>
  ```
- The `linkfile` tag creates a link from the `tools/` folder in your meta-layer project to the root of your Yocto project, facilitating build command execution.

## Installing the Repo Tool
Google's repo tool parses the manifest file and clones all repositories into their designated paths.
```bash
mkdir ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=~/bin:$PATH
```

## Initializing the Build Directory
- Use the `-m` parameter for the XML file and `-b` for the branch of your manifest directory.
```bash
cd ~/winYocto
repo init -u https://github.com/YourUsername/c444-manifest-mylayer.git -b main -m itx-p-c444_5.15.32.xml
repo sync
```

## Building Your Image
```bash
MACHINE=imx8mq-itx-p-c444 DISTRO=c444-xwayland source mylayer-setup-release.sh -b build
```

## Testing and Validation
- Rigorously test the built image in your target environment.
- Confirm that all custom features and configurations function as intended.

## Troubleshooting
- Verify correct specification of layer paths in `bblayers.conf`.
- Inspect for syntax discrepancies in your recipes and append files.
- Consult the Yocto Project documentation for common troubleshooting tips.

## Further Resources
- [Yocto Project Documentation](https://www.yoctoproject.org/docs/)
- [BitBake User Manual](https://www.yoctoproject.org/docs/latest/bitbake-user-manual/bitbake-user-manual.html)

---