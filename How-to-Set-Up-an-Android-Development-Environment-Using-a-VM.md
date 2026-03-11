Welcome to the Beginner-Guide-to-VM-Setup wiki!

Here is the updated full blog with a new **Required Downloads and Tools** section built in.

# Beginner Guide to VM Setup for Android Development

## Introduction

Setting up a virtual machine, or VM, is a practical way to prepare a clean Android development environment. A VM gives you a separate workspace for your tools, files, and settings, which can reduce software conflicts and make troubleshooting easier. This guide walks through a simple setup process for creating a VM, installing Android tools, documenting the environment in GitHub, and using MIT App Inventor as a beginner-friendly support tool.

## Why use a VM for Android development

A VM helps keep Android development tools organized in one dedicated environment. Instead of installing everything directly on your main system, the VM acts like a separate computer inside your computer. This is useful because Android Studio, the Android SDK, and the Android Emulator all require configuration and updates. Android Developers specifically supports development with Android Studio and recommends the Android Emulator as the preferred method for testing apps without a physical device. 

A VM also gives you a cleaner place to test, experiment, and build projects without changing your main system too much. This can be especially helpful if you want to keep your development tools, notes, screenshots, and project files together in one place.

## What you need before starting

Before setting up the VM, make sure you have:

* a computer with enough memory and storage to run a virtual machine
* virtualization software such as VirtualBox or VMware
* internet access for downloads and updates
* space for Android Studio, SDK components, and emulator files
* a simple folder organization plan for projects and documentation

If you prefer, a cloud-based environment can work for some workflows, but a local VM is often one of the easiest ways to build a stable practice environment.

## Required downloads and tools

Here are a few common items you may need to download before or during setup.

**1. Virtualization software**
To create the VM, you need virtualization software. A common option is **Oracle VirtualBox**, which Oracle provides on its official downloads page. VMware is another option, but VirtualBox is often a straightforward starting point for personal and educational use.

**2. Operating system image for the VM**
After choosing virtualization software, you need an operating system to install inside the VM. One common choice is **Ubuntu Desktop**, which is available from Canonical’s official download page. Ubuntu is widely used for development work and is free for personal use. 

**3. Android Studio**
The main IDE for Android development is **Android Studio**. Android Developers identifies it as the official IDE for Android app development and provides download and installation instructions on its official site. 

**4. Android SDK tools and emulator images**
Android Studio includes access to SDK tools, and the SDK Manager lets you install platform tools, build tools, and emulator system images. Android Developers notes that the Android Emulator is the preferred method for testing apps across device configurations without needing a physical device. 

**5. GitHub Desktop**
If you want a simple graphical tool for working with GitHub repositories, **GitHub Desktop** is useful. GitHub describes it as a way to simplify your development workflow, especially if you do not want to rely only on command-line Git. 

**6. MIT App Inventor tools or companion setup**
MIT App Inventor runs in the browser, but its official setup materials explain that you can test apps using the **MIT App Inventor Companion app** on a phone or tablet over Wi-Fi. MIT also provides setup guides, beginner tutorials, and build/install instructions. 

### Example official links

* VirtualBox downloads: Oracle VirtualBox official downloads page. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* Ubuntu Desktop download: Canonical official download page. [Ubuntu](https://ubuntu.com/download/desktop)
* Android Studio download: Android Developers official download page. [Android Developers](https://developer.android.com/studio)
* Android Studio install guide: Android Developers official installation page. [Android Developers](https://developer.android.com/studio/install)
* GitHub Desktop: official GitHub Desktop download page. [GitHub](https://desktop.github.com/download)
* MIT App Inventor get started: official MIT App Inventor page. [appinventor.mit.edu](https://appinventor.mit.edu/explore/get-started)

## Step 1: Choose your virtualization option

The first step is deciding what software you want to use to create the virtual machine. VirtualBox is a common choice because it is cross-platform and openly available from Oracle. Once you install the virtualization software, you can begin building the VM that will hold your Android development tools. 

## Step 2: Create the virtual machine

After installing your virtualization software, create a new virtual machine and choose an operating system that supports Android Studio. Windows and Linux are both workable options, and Ubuntu is a common Linux choice because it is easy to download and well supported. 

When creating the VM, give it:

* enough RAM to run Android Studio smoothly
* enough storage for the IDE, SDK files, and emulator images
* a clear name such as **Android Development VM**

After that, install the operating system and complete the basic setup steps such as updates, user account creation, and internet access.

## Step 3: Prepare the environment

Once the VM is running, create folders for the work you plan to keep inside it. A simple structure might include:

* Projects
* Downloads
* Screenshots
* Documentation
* Backups

This makes it easier to stay organized as you install tools and begin building apps.

## Step 4: Install Android Studio

Next, download and install Android Studio. Android Developers provides both the direct download page and the full installation guide. During setup, install the recommended components, including Android Studio, the Android SDK, and Android Virtual Device support. 

## Step 5: Configure the Android SDK

After Android Studio is installed, open the SDK Manager and install the development components you need. At a minimum, you will usually want:

* SDK platform tools
* build tools
* at least one Android system image for an emulator
* any recommended updates

Android Developers notes that SDK Platform-Tools include tools such as `adb` and `fastboot`, though most app developers use the copy installed by Studio. 

## Step 6: Create an Android Virtual Device (AVD)

Once Android Studio and the SDK are ready, create an AVD. An Android Virtual Device is an emulator configuration that models a real Android device. Android Developers recommends the Android Emulator because it lets you test across device configurations and Android API levels without needing physical hardware. 

To create one:

* open Android Studio
* go to the AVD Manager
* choose a hardware profile
* choose a system image
* finish the setup with the recommended defaults unless you need something specific

## Step 7: Test the setup with a simple project

Once the emulator is ready, create a basic Android project and run it. Android Developers provides beginner materials for building a simple app in Android Studio, and this is a good way to confirm your setup works. 

This test checks that:

* Android Studio opens correctly
* the SDK is configured correctly
* the emulator launches
* the project builds and runs

If the emulator takes a while to start, let it finish booting before assuming there is a problem.

## Step 8: Practice using the IDE tools

After the environment is working, spend time getting comfortable with the IDE. Focus on:

* the Project window
* editor tabs
* Logcat and monitoring tools
* code completion
* breakpoints and debugging

This is an important part of setup because installing the software is only the beginning. You also need to understand the workspace where development actually happens. 

## Step 9: Use GitHub to document your setup

After the environment is working, create a GitHub repository to document the setup and keep your notes organized. GitHub explains that repositories let you store, share, track changes, and collaborate on code and related files. A README or Wiki page is a good place to record:

* installation steps
* project notes
* troubleshooting tips
* screenshots
* useful links

This gives you a clear record of what you installed and how your environment was configured. 

## Step 10: Use MIT App Inventor as a beginner-friendly support tool

MIT App Inventor is useful if you want a simpler way to learn app structure before writing traditional Android code. MIT describes it as a browser-based tool with setup instructions, a Designer and Blocks Editor overview, beginner tutorials, and build/install guidance. It can help you understand screens, components, events, and logic while your Android Studio environment gives you a more complete development setup. 

## Troubleshooting tips

If something goes wrong during setup, check:

* whether the VM has enough memory and storage
* whether internet access works inside the VM
* whether Android Studio finished installing all required components
* whether the emulator image downloaded correctly
* whether virtualization is enabled properly on the host machine

It is normal for setup to take time, especially when large downloads and emulator images are involved.

## Conclusion

Setting up a VM for Android development is a practical way to create a dedicated workspace and keep your tools organized. By installing virtualization software, adding an operating system, setting up Android Studio and the SDK, creating an emulator, and documenting your process in GitHub, you build a strong foundation for future Android projects. MIT App Inventor can also support the learning process by providing a simpler way to explore app design and logic before moving into full Android development. 