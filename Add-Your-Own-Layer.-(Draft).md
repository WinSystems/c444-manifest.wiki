# Customizing Your Yocto Image

## Introduction
Welcome to our Yocto image customization guide. Our Yocto image offers a flexible and customizable platform, tailored to meet your specific requirements. This document provides instructions on how to add your own layer to our default Board Support Package (BSP), enabling the integration of specific features and functionalities that align with your project's objectives.

## Prerequisites
Before you begin, ensure you have:
- Basic understanding of Yocto Project and its layering system.
- Yocto Project environment set up as per the official Yocto Project documentation.
- Access to the default BSP provided by us.

## Adding Your Custom Layer
Follow these steps to add a custom layer to your Yocto build:

1. **Create Your Layer:**
   - Run the following command in your Yocto Project directory:
     ```bash
     bitbake-layers create-layer path/to/your-layer
     ```
   - Replace `path/to/your-layer` with your desired directory path.
   - This command creates a new layer directory with basic configuration files.

2. **Add Your Layer to the Build:**
   - To include your layer in the build, use:
     ```bash
     bitbake-layers add-layer path/to/your-layer
     ```
   - This adds your layer to the `bblayers.conf` file.

3. **Customize the Layer:**
   - Inside your layer directory, you can add recipes, append files, and modify configurations.
   - Use recipes to add new packages or modify existing ones.
   - Append files (`.bbappend`) to override or extend existing recipes.

4. **Build Your Custom Image:**
   - After customizing, build your image using:
     ```bash
     bitbake your-image-name
     ```
   - Replace `your-image-name` with the name of your target image.

## Configure your own Manifest to Build your layer automatically.
#### Requirements
- Create Manifest repo
- Create Meta Layer repo

#### Creating your Meta Layer Repo
Go to Github and create a repository with public visibility.
Exmaple: https://github.com/WinSystems/meta-mylayer

#### Creating your Manifest Repo
We recommend Forking our Manifest from Github to make it easier for you to pull updates from our manifest repo.
https://github.com/WinSystems/c444-manifest/tree/5.15

If you are forking our Manifest repo, don't forget to takeout the checkmark for "Cloning only the main branch".

#### Linking your Meta Layer repo to your Manifest
We are going to modify the XML Manifest file itx-p-c444_5.15.32.xml(latest release) to include your meta layer.

After out Meta Layer and Manifest repos are created, 
click on <>Code and copy the HTTPS link from your Meta repo.

Here is how to link looks in our example repo.
https://github.com/WinSystems/meta-mylayer.git

You are going to add that link on your XML file. Copy thge entire link and discard the `.git` at the end of the link and add a `/`
The HTTPS link has to be in the following format.
```xml
  <remote fetch="https://github.com/WinSystems/meta-mylayer/" name="mylayer"/>     
```
The name Tag contains a reference to the link of our meta repo. 
`name="mylayer"` 

Our next step will be making sure our Meta Layer repo gets cloned and places in the correct path.
```xml
<project remote="mylayer" name="meta-mylayer" path="sources/meta-mylayer" revision="itx-p-c444_5.15.32" >
    <linkfile src="tools/mylayer-setup-release.sh" dest="mylayer-setup-release.sh"/>
</project>
```
The TAG `remote="mylayer"` makes reference to out remote link. Another tag that is important is our `revision` tag. It contains a reference to the branch that will be cloned in our Yocto project.

This piece of XML code will create a link from the tools/ folder located in our meta-layer project and link it to the root of our Yocto project.
```xml
<linkfile src="tools/mylayer-setup-release.sh" dest="mylayer-setup-release.sh"/>
```
We need to link it so we can run our build command. It makes paths easier when its located in the root of the project.



## Install Repo tool
The repo tool is provided by Google and it will parse the manifest file and clone all Repos into their respective paths.
```bash
   mkdir ~/bin
   curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
   chmod a+x ~/bin/repo
   export PATH=~/bin:$PATH`
```

## Initialize Build directory.

The `-m` parameter is for the XML file that you want to use to initialize your project.
The `-b` parameter is for branch of your manifest directory.

```bash
    cd ~/winYocto
    repo init -u https://github.com/WinSystems/c444-manifest-mylayer.git -b main -m itx-p-c444_5.15.32.xml
    repo sync
```

## Testing and Validation
- Test the built image in your target environment.
- Validate that all custom features and configurations are working as expected.

## Troubleshooting
- Ensure the layer paths are correctly specified in `bblayers.conf`.
- Check for syntax errors in your recipes and append files.
- Refer to the Yocto Project documentation for common issues.

## Further Resources
- [Yocto Project Documentation](https://www.yoctoproject.org/docs/)
- [BitBake User Manual](https://www.yoctoproject.org/docs/latest/bitbake-user-manual/bitbake-user-manual.html)

---