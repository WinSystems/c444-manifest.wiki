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