For introduction to eeDAP and the HTT Data Collection Project, please see [Wiki Home](https://github.com/kate-elfer/eeDAP/Home)
----
# Table of Contents:
 * [Introduction](#Introduction)
 * [Getting Started with eeDAP](#getting-started-with-eedap)
      * [Download and Install](#download-and-install)
      * [Run Software](#Run-Software)
      * [Camera Setup, Test, and Alignment](#camera-setup-test-and-alignment)
      * [Stage](#Stage)
      * [Software Requirements & Possible Errors](#Software-Requirements)
      * [Input File](#Input-File)
      * [Output File](#Output-File)
 * [Workflow: Operator Needs](#Workflow)
      * [eeDAP Administrator Input Screen Window](#eeDAP-Administrator-Input-Screen-Window)
      * [MicroRT Registration](#MicroRT-Registration)
      * [GUI Welcome Page Window](#GUI-Welcome-Page-Window)
      * [Experiment Interface](#Experiment-Interface)
      * [Thank You & Directory Structure](#Thank-You-Window)
 * [Study Essentials](#Study-Essentials)

----
 
 
# Introduction
 
This is a tool to design and execute correlated optical and digital pathology reader studies. This application supports two modes of reading, Digital and Microscope Real-Time viewing (MicroRT). Digital mode uses a set of regions of interest (ROIs) identified and extracted from digital whole slide images (WSIs). MicroRT mode offers the reader a real-time view of the identical set of ROIs from a glass slide, through the optics of a microscope. 

In other words, the two modes are registered to one another. Furthermore, this tool allows for the administrator of the study to have a high level of control over the format of the tasks presented to the readers through specifications in an [input file](##Input file). 

Several simple default tasks are available to the administrator: multiple choice, continuous sliders, or binary responses.

These simple tasks can be modified through a graphical user interface in conjunction with moderate MATLAB programming skills. Furthermore, the administrator can also specify whether the reader is allowed to pan or zoom while confirming in real time the registration of MicroRT ROIs and Digital ROIs. The ability to either present the readers with an analog image (MicroRT) or a digital image of the same specimen ROI allows for the reduction or elimination of a large source of variability in comparing these modalities: the cells being viewed. The registration of areas strengthens the evaluation of digital pathology and its comparison to the microscope.

### Common Abbreviations

Abbreviation  | Full Name
--------------|-------------
WSI, WSIs     |	Whole Slide Image(s)
ROI, ROIs	    | Region(s) of Interest
MicroRT	      | Microscope Real-Time Viewing
RT	          | Real Time
FoV	          | Field of View
Administrator |	The (task) administrator is responsible for task set-up and monitoring
Reader        |	Person evaluating the ROIs
IOP           |	Intermediate Ocular Plane
FN            |	Field Number

### Credits
 *	Brandon Gallas: 6/2012-Present   
    *	Project Lead and software development
 *	Adam Ivansky: 6/2012-8/2012
    *	Original Creator
 *	Tyler Keay: 7/2012-4/2013
    *	Create user manual, improve eeDAP workflow and registration precision, consolidate distribution and create self-contained software package, modify hardware for simultaneous viewing of specimen (camera and eyepiece), manage first pilot study
 *	Niel O’Flaherty: 7/2012-4/2013
    *	Evaluate registration precision, investigate WSI file formats and resolution (physical relationship between WSI resolution, the camera, and stage steps), organize hardware specifications and manuals
 *	Qi Gong: 10/2014-2020
    *	Extend eeDAP software to USB camera; Ludl 6000 and Prior Stages; Create linux version of eeDAP; Create new features, debug and improve performance; Create “Stage and Camera Control” Software to test and control the camera and microscope stage outside eeDAP files; Create user manual with Dr. Explain; Public code and release version on GITHUB
 *	A. Jessica Handoko: 10/2015
    *	Update user manual for readability; Use Github to track changes and updates to manual; test eeDAP
 *	Sarah Dudgeon: 2019-12/2021
      *	Update user manual; Test eeDAP
 *	Katherine Elfer: 12/2020-Present

#### Other Contributors:
 *	Wei-Chung Cheng
 *	Stephen Hewitt
 *	Catherine Conway
 *	Marios Gravielides
 *	Adam Wunderlich
----

# Getting Started with eeDAP
Information on how to download, install, and run eeDAP. eeDAP is available for download for Windows and Linux users.

eeDAP is used to design and complete an associated optical and digital pathology reader study. Users will have two options either Micro RT or Digital.

## Download and Install
Go to https://github.com/DIDSR/eeDAP. Download the latest version from the GitHub eeDAP Release Page.
[IMAGE: GITHUB]
There are three versions inside. Two are for windows system (with and without admin privileges). The other is for linux system.

### Install eeDAP according to what system you have:
Windows with admin privileges (.exe):
 1. Click the eeDAP_windows.exe file to install the eeDAP.
 2. Click eeDAP.exe file to launch eeDAP.

#### Notes:
1. The default installation directory is "C:\Program Files". But we don't recommend that you install eeDAP in this administrator directory, due to potential file saving problems. We recommend that you install eeDAP in a directory where users have read/write permissions.
2.  The eeDAP installation automatically creates a shortcut to eeDAP.exe. However, the properties of this shortcut do not define the "Start in" directory. The field is empty. User should manually add the eeDAP installation path. To access the properties, right-click the shortcut.

#### Windows without admin privileges (.zip):
 1. Extract the zip file.
 2. Click eeDAP.exe file to launch eeDAP.

#### Linux:
 1. Extract the eeDAP_linux.zip file
 2. Open a terminal and visit the extracted folder
 3. In terminal input "./run_eeDAP.sh" + " " + "matlab runtime libraries directory"


## Run Software
If this is your first time using eeDAP, we recommend you use the links in this page to go to the [Workflow Description for Technicians](#Workflow) and view the video manuals:

 * Digital: https://www.youtube.com/watch?v=8fOYwzjwIAc. 
 * MicroRT: https:// www.youtube.com/watch?v=L81Brta9_3E


#### How to run sample eeDAP input file
**(sample_input_svs.dapsi)**

Download Sample WSI Image:

  1. Download the WSI from CMU openslide page: http://openslide.cs.cmu.edu/download/openslidetestdata/Hamamatsu/CMU-1.ndpi
  2. Save it to your computer (directory should be same as wsi_slot_x in input file)
[Setting up Hardware](##Setting up Hardware)

When opening eeDAP, the application does not open immediately, it may take a few seconds to open.

##### Load input file

  1. From the [eeDAP Administrator Input Screen](##eeDAP Administrator Input Screen Window) window, click the button "Click to browse for .dapsi input
file."
 2. Navigate into the folder "sample_inputfiles" and select one of the input files according to the given WSI image, camera, stage, and microscope.
 3. Extract the chosen sample file by clicking "Extract ROIs".
 4. Select viewing mode, Digital or MicroRT 5. Click Start button to begin (If MircoRT is chosen, continue to [Serial Port configuration] or MicroRT Registration. If Digital is chosen, continue to eeDAP study).

In MicroRT mode, user needs to do [MicroRT Registration].
**Both the WSI and corresponding glass slide is needed for MicroRT**

#### eeDAP Study
 1. Input user ID and click Next (Micro RT Model continue to 2, Digital Model bypass to 6)
 2. Mircoscope stage will automatically move to last know tissue location and do "Fast Registration"
 3. Focus microscope and check registration result, registration may fail due to unfocused tissue (Passed registration bypass to 6)
 4. If registration is not valid, click on "Reset". If the registration is valid, skip to step 6. 
 5. Then select either "Fast Registration" or "Best Registration" in the [control panel]
 6. Follow the [task instructions] to complete each given tasks and press nex
 7. Use the [control panel] to manage the studies 
 8. When you reached the end "Thank You" will appear, click Next to save your data and exit

#### eeDAP Results
1. From "sample_inputfiles" folder click on "Output_Files"
2. Output file name is formated by, "Study Model, User ID, Time, & Input File Name .dapso"
3. Output tissue images folder name is formated same as the output file
4. Output task results are formated by, "Task Name, Task ID, Task Order, Slot (Where the glass was placed)"

### Setting Up the Hardware
 1. Install the camera on the microscope and connect it to the computer
 2. Following the "Camera Setup and Test" page, download and install the camera driver
 3. Test and align the camera
 4. Connect the stage controller with microscope and the stage to the computer
 5. Following the "Stage Setup & Test" page, download and install the stage driver
 6. Check and test the connecting status between the computer and joystick

### MicroRT Registration

##### Low Resolution Registration (More info on Low Resolution Page)
  1. Place selected tissue glass (label_pos) onto the stage and change lens (mag_lres) according to the [input file]
  2. Move stage using the joystick and center and focus a unique location (that stands out on the thumb WSI) on the tissue and click Take Stage Position
  3. Click the same unique location on the thumb WSI and click Take WSI Position
  4. Check results, Click on "Registration is Good!" if the registration is accurate
  5. If results are accurate, repeat steps 2,3, and 4 with 2 other unique points
  6. Select Load last calibration (Zoomed in image will appear)

To skip High Resolution Registration and use only Low Resolution Registration, click on Finish
Registration (Not recommended)

##### High Resolution Registration (More info on High Resolution Page)
  1. Change lens (mag_hres) according to input file, the WSI will show the zoomed up area on the screen
  2. Click on GoTo Position, the stage will move automatically to previously taken Stage Position (Low Resolution)
  3. Adjust and center the stage using the joystick to a unique location in the same ROI of the low	resolution registration (that stands out on the thumb WSI) and click Take Stage Position
  4. Click the same unique location on the thumb WSI and click on Take WSI Position
  5. Check results, Click on "Registration is Good!" if the registration is accurate
  6. Repeat steps 2,3,4, and 5 with the 2 other unique points

##### Camera and Eyepiece Registration
 * If this is the 1st time, do not skip. If done before, press Skip Offset
  1. In the camera image, move the center of reticle to one small cell
  2. Click Feature Centered in Camera
  3. Look through the eyepiece, move the center of reticle to the same small cell
  4. Click Feature Centered in Eyepiece

##### Default Tasks
There are several default tasks that come with the eeDAP installation. They can be separated by the baseline of registration:
##### Base on WSI: User should pre-define Region Of Intereting (ROI) in input file based on WSI (center and size of ROI). It is available in both MicroRT and Digital Modes.
  1. MicroRT: GUI window shows WSI ROI. Microscope stage automatically move to the same ROI on glass slide.
  2. Digital: GUI window displays WSI ROI.

##### Base on Microscope:

User does not need to pre-define ROI in input file. It is only available in MicroRT Mode.
 * MicroRT: User uses joystick to move microscope to a region. eeDAP extracts the same ROI on WSI and displays on GUI window

Note: Most of the text that appears in the data collection GUI can be customized in the input file. The format is showed [Input File](## Input File)

##### Base on WSI
 * mark1:
    * Description and purpose: Select a reason in WSI (e.g. find a mitosis), eeDAP can save the X-Y coordinates on the ROI and WSI (Figure 1).
    * Procedure: Click on image in the region of the cell that is specified in the description.

 * count, count_imagescope,count2_imagescope:
    * Description and purpose: Count the number of cells that appear to accommodate the description (Figure 2).
    * Procedures:
      1. Enter the number in the block.
      2. Count_imagescope, count2_imagescope allow user to use annotation in imagescope to point out the cells and save the annotation.

Note: After make all annotations in one image, please close curret image and click save
annotation. eeDAP will automatically move the annotation to output folder.

 * radio1of4:
    * Description and purpose: Select the one of the options that accommodates the description (Figure 3).
    * Procedures: Select one option out of four.

 * slider:
    * Description and purpose: Rate the cell or tissue based on description (Figure 4).
     * Procedures: Use 0-100 slider or type the number.

 * mitotic_train:
    * Description and purpose: Answer described questions (Rating and pre-defined check boxes), and show expert results.
       * Pre-defined check boxes:
         1. Spindle darker (general)
         2. Ropy, hetero. texture (general)
         3. Visible cytoplasm (general)
         4. Not apoptotic: brown stain or dissolving, shrinking (general)
         5. Spindle area majority of cell, N/C~2 (prophase)
         6. Spindle aligned with cell (metaphase)
         7. Two spindles have formed (anaphase)
         8. Two cell membranes visible (telophase)
    * Procedures:
         1. Check all the boxes that apply to the image.
         2. Using the slider or by typing the number, give the tissue a score.
         3. Click on "expert results" (Boxes highlighted are incorrect, Highlighted number is correct).

 * mitotic_expert:
    * Description and purpose: Answer described questions (Free text, rating and pre-defined check boxes).
    * Procedures:
      1. Write a discripition of what you observe in the image above.
      2. Click "Next Part" botton.
      3. Check all the boxes that apply to the image above.
      4. Using the slider or by typing the number, give the tissue a score.



##### Base on Microscope

 * get_WSI_position:
     * Description and purpose: Get WSI position for an interesting ROI find in microscope.
     * Procedures:
      1. Uses joystick to move microscope to a region.
      2. Click "Get WSI ROI Position" button to extracts the same ROI on WSI and save its position.
Note: In input file, do not need to define slot ID and ROI center position.

 * Dynamic Stop and Start
     * _Dynamic Stop:_ eeDAP records reading result task by task continually. If the reader only finishes part of tasks in an input file, eeDAP generates a temporary output file that records finished results. The temporary output file is saved in "Output_Files" folder.
     * _Dynamic Start:_ eeDAP can continue unfinished task. eeDAP can load in a temporary output file and continue where left off. When a reader browses the temporary output file, the reader should set browsed file format to "All Files". eeDAP will generate a "Output_Files" folder in the temporary output file directory and save the new output file in it.

----
 
# Hardware and Software Requirement
Directions on how to set up the hardware and all the equipment to complete the experiment

### Software Summary:
A list of all installed Software:
 * Matlab 2021a - version 9.10.01649659
   * License: 659504
   * OS Windows 10 Pro Version 10.0
   * Java Version: Java 1.8.0-202-b08 (SDK)
   * **Image Acquisition Toolbox** -> Operating on TRIAL License
      * Point Grey Camera Support from Image Acquisition Toolbox
   * Image Processing Toolbox: 11.3
   * Matlab Compiler: 11.3
   * Matlab Compiler SDK: 8.2
   * Signal Processing Toolbox: 8.6
   * Statistics and Machine Learning Toolbox 12.1
 * Matlab Bioformats 6.3.1 - Requires Java 8 (or higher) SDK from Open Microscopy Environment (OME)
 * Camera Drivers (1394camera646.exe DCAM Driver & Fly Capture 2.11 for USB for Camera: PointGrey Color USB3)
   * http://www.cs.cmu.edu/~iwan/1394/downloads/index.html
   * https://flir.app.boxcn.net/v/Flycapture2SDK 
 * Microsoft Office
 * Smartgit
 * Leica Aperio Imagescope
 * Team Viewer
 * Process Explorer
 * Zoom 
 * Fiji (FIJI is just ImageJ)
 * Prior Scientific (Pior III USB Driver for Prior Stage)
 
## Camera

**Requirements**

The code is written to work with DCAM and USB compatible cameras.
eeDAP requires camera images to be RGB24 (8 bit for each channel).
eeDAP requires camera images to have width > 640 and height > 480.
FDA has used 3 Point Grey cameras for this eeDAP software

**Cameras Used (Past and Present):**
 
 *	Name and Model: **Point Grey Grasshopper Color (GRAS-03K2C-C)**
    * Interface: Firewire 1394
    * Specifications: (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper_Specifications.pdf)
    * Technical Manual (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper_Technical.pdf)
 * Name and Model: **Point Grey Flea2 Color (FL2G-50S5C-C)**
    * Interface: Firewire 1394
    * Specifications: (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper_Specifications.pdf)
    * Technical Manual (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper_Technical.pdf)
 * Name and Model: **Point Grey Grasshopper3 Color (GS3-U3-50S5C-C)**
    * Interface: USB
    * Specifications: (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper3_USB3_Specifications.
    * Technical Manual (https://github.com/DIDSR/eeDAP/blob/master/000_docs/hardware_manual/Camera/Grasshopper3_USB3_Technical.User could

## Camera Setup, Test, and Alignment
For Point Grey camera, users need install special diver to run it under eeDAP software.

### Camera Setup

#### Windows:

After plugging in the camera (USB), you should disable the default Windows driver and update the driver for the attached device to the industry standard driver.

**Download, Install, and Test DCAM Driver:**

  1. Go to Carnegie Melon (CMU) Download Driver Page
  2. In the Download tab, click “I agree to the Terms of the LGPL”.
  3. Download 1394camera646.exe
  4. Click Installation tab and install the driver following the instruction
  5. Select "1394CameraDemo32.exe" and run it

**Download, Install, and Test Fly Capture Driver:**

  1. eeDAP 5.0 and high versions only support the 2.11 version of FlyCap2, while the old versions only support the 2.5 version of FlyCap2
  2. Based on camera model, download driver from: https://www.ptgrey.com/support/downloads
  3. Install the FlyCap2 and test camera through it
  4. Restart computer

#### Linux:
In Linux, users should install two packages libdc1394-22 and libraw1394-11, as mentioned in the documentation link below, http://www.mathworks.com/help/imaq/linux-dcam-ieee-1394-hardware.html. If the users don't run the eeDAP under a root account, users need provide permission to the account they want to use. 

They could log in to root account and use following command to provide permissions.

  1.  Command "nano /etc/group"
  2. Add linux account name to video group
  3. logout and relogin linux account.

#### Camera Test:
You can test your camera's connection to MATLAB outside or inside of the eeDAP software by using the Image Acquisition (imaq) Toolbox (imaqtool). 

Within eeDAP, if MicroRT mode is selected you can click "configure camera":
 
 * This launches a Matlab utility which is an interactive GUI that allows you to explore, configure, and acquire data from your installed and supported image acquisition devices. 
 * If this doesn't work, Matlab can't find your camera. (Whenever you plug-and-play a camera, Windows enables the default Windows driver, which may actually be the camera manufacturer's driver. If the default Windows driver isn't DCAM compatible, Matlab can't find your camera.)

#### Alignment
Depending on hardware, you may have the ability to completely align the camera with the eyepiece by rotating and shifting the camera. This process is made possible by loosening and tightening one - three screws on the camera mount. This can only be done while setting up the equipment and before beginning the experiment. 

The alignment should persist over time and need none to few adjustments unless the screws are ineffective or the system is bumped. A calibration slide, reticle, and virtual reticle are very useful for this alignment. A good camera mount also has a focus screw that can be adjusted so that the camera and the eyepiece are nearly in focus at the same time.

  1. Place the grid slide on the stage and change to the highest magnification optics (Figure 1)
  2. Look through the eyepiece and focus the microscope.
  3. Still looking through the eypiece move stage to let the reticle just touch the boundary of the gird corner.
  4. Depending on your camera:
      i. If you are able focus your camera, don't focus camera image using your   microscope
      ii. If you are unable to focus your camera, focus camera image using your microscope
  5. Loosen the screws around camera. (Figure 3)
  6. Use your hand to adjust the camera to make the reticle in camera image just touch the same boundary of the gird corner.(Figure 2)
  7. Hold the camera and while looking at the camera image, tighten the screws until it is aligned.
  
 **Note:** 

  1. Small shift could be solved by eyepiece and camera register processing.
  2. Large shift might influence the fast registration during task. Because our fast registration use a small center area of camera image, lager shift between eyepiece and camera will lead outstanding feature goes out of the camera registration area. Best registration is another method to solve the large shift problem.



## Stage
We have used following 3 stage controllers (Name and model Interface):

 1. **Ludl (MAC5000) RS232** 
    * Specifications and Manaul (http://ludl.com/
downloads/?wpdmc=mac5000)
 2. **Ludl (MAC6000) RS232**
    * Specifications and Manual (http://ludl.com/
downloads/?wpdmc=mac6000)
**Note:** MAC6000 uses same command as MAC5000
 3. **Prior ProScan III** (H31XYZE-US/A) 
    * USB Specifications and Manual (http://www.well.ox.ac.uk/_asset/file/prior-proscan-iiimotorised-stage-controller-manual.pdf)

We use following 3 stages in development:

  1. Name and model: Marzhauser (SCAN 8Praparate Axioplan2)
    * Specifications (http://www.marzhauser.com/en/pim/produktdetail-popup.html?
view=details&pimid=a210&no_cache=1&m=null&p=null)
    * 8 slots (Works with Ludl controllers)
 2. Name and model: Ludl (96S109- LE2)
    * Specifications (http://www.bioimagingsolutions.com/Ludl/ludl_bioprecision_upright_96S100.html)
    * 5 slots (Works with Ludl controllers)
 3. Name and mode: Prior (H101A/B)
    * Specifications (http://www.prior-us.com/files/H101A%20ProScan%20Stage%20Datasheet.pdf)
    * 4 slots (Works with Prior controllers)

### Stage Setup and Test

#### Windows system:

  1. Users can find the stage by Start -> Control Panel -> Device Manager -> Ports(COM & LPT). The name of the Port should be something like Prolific USB-to-Serial Comm Port (COM*).
  2. Choose COM* in eeDAP to connect with stage.
  3. Download and install the proper driver

##### **Prior Stage:**
**Downloading Stage Driver:**

  1. Go to Prior offical Download Center Website: http://www.prior-us.com/Customer-Support/Download-Centre/
  2. Download the "ProScan III USB Driver" and software depend on operating system.

**Installing Stage Driver:**

  1. Make sure the stage is connected before installing
  2. Install driver from device manager.
Option: Try to use Prior software control the stage.

##### **Ludl Stage:**
Normally User can use default driver. User can also download driver and software from Ludl official download page: http://ludl.com/downloads/.

#### Linux
Use the stage by command: "ls -l /dev/tty*".

The port of stage name could be "ttyUSB0". As the default setting of matlab only automatically recognizes serial port names of the form /dev/ttyS[0-255]. 

User should create a symbolic by command "ln -s /dev/ttyPS0 /dev/ttyS101" under root account. The S101 could be any integer port between S101 to S109. And please choose the same prot in eeDAP software. The following link provide detail information about build link: Building link

If the users don't run the eeDAP under root account, users need provide permission to the account they want to use. They could log in to root account and use following command to provide permissions:

  1. Serial prot permission: "chomd 777 /dev/ttyXXX", where ttyXXX is the port name like ttyUSB0
  2. Lock group permission:
    i. Command "nano /etc/group"
    ii. Add linux account name to lock group
    iii. logout and relogin linux account.

### Stage Test:
When the user selects the mode to be "MicroRT", Microscope Real Time, the program will force the user to set the communication port for the stage. The stage must be plugged into one of the communication ports, and the correct communications port must be selected.

## Microscopes

A helpful resource for the microscopy novice and intermediate user:
 * [Nikon's Microscopy University](https://://www.microscopyu.com/) 
 

Here are a couple notes on understanding the size of the field of view and the size of the intermediate image (the apparent size of the image viewed by the pathologist).

"The diameter of the field in an optical microscope is termed the field number and represents the diameter of the field measured in millimeters at the intermediate image plane."
Microscopy from the very beginning - Carl Zeiss, Inc.:http://www.microscopy-news.com/news/carl-zeissmicroscopy-from-the-very-beginning.html
"Eyepieces (or oculars) are the magnifiers with which you view the intermediate image in the microscope, produced by the objective and the tube lens. In the Axiolab microscope, the intermediate image has a useful diameter of 20 mm. Eyepieces are not just simple lenses, but are corrected optical systems consisting of several lenses. It would be a pity if the intermediate image produced with such sophisticated optics were to be impaired just before it reaches the eye.

Normally, the additional magnification provided by the eyepiece is 10x. The intermediate image in this example then has a diameter of 20 cm at a reading distance of 25 cm to the eye. A comparison: this diameter is about as large as the width of this page."

#### Types of Microscopes
There are currently only two microscopes that we have used with the software. The basic microscope requirements are the following:

 1) It has a trinocular tube: a camera can be mounted and the camera view is the same as the eyepiece view.
 2) It is compatible with one of the computer controlled stages.

**Note: Kohler illumination calibration tutorial https://www.microscopyu.com/tutorials/kohler**

### Reticles
A reticle is placed in eyepiece at Intermediate Ocular Plane (IOP). It is used to define the position of the tissue under microscopes.



### Scanners
These are currently 4 different scanners we have tested with the eeDAP software.
The scale factors can also be found embedded in the image files.

Scanner Name Description

  * Hamamatsu Nanozoomer 2.0HT (at NIH AT)
  * scan_scale at 20x = .4558um/pixel
  * scan_scale at 40x = .2279um/pixel
  * Aperio CS (at NIH ATC and FDA White Oak)
    * scan_scale at 20x = 0.50um/pixel
    * scan_scale at 40x = 0.25um/pixel
  * Aperio T2 (at NIH AT) 
  * Specs are the same as Aperio CS.
  * Aperio Scanscope XT 
  * Specs are the same as Aperio CS.

## Software Requirements
As you use the software there are some requirements that should be followed for the software to run smoothly.

**Here are some instructions on how you will be able to fix problems you may come across when using eeDAP.**

### Read and Extract WSI Image
There are two methods to extract ROI from WSI image "BIO formats" and "Image Scope". The individual pages for the methods will go into more depth with the details of each of them.

### BIO Formats
Bio-Formats is currently being used in eeDAP. It is a stand-alone Java library for reading and writing life sciences image file formats. It is capable of parsing both pixels and metadata for a large number of formats, as well as writing to several formats. It was developed by the Open Microscopy Environment consortium, including development teams at LOCI at the University of Wisconsin-Madison, University of Dundee and Glencoe Software. Licensing and citing information is on the OME licensing page.

The primary goal of Bio Formats is to facilitate the exchange of microscopy data between different software packages and organizations. It achieves this by converting proprietary microscopy data into an open standard called the OME data model, particularly into the OME-TIFF file format.

#### WSI Formats
The current version of BIO Formats can load these types of images:

 * .svs
 * .ndip
 * .tiff

#### BIO Formats: Possible Errors
The BIO formats might have some problems when extracting the WSI. 

In this section we show two normally
errors and the solving methods:

  1.	Image File is too Large [FIGURE] This error is because the input WSI image file is too large. Now we are using 5.1.2 version Bio formats. It works for file smaller than 4 GB. If you want to use a larger image, you might face this problem.
  2.	Out of Memory/Storage When we process a large image, there might be an error message about being out of memory. For large image a minimum of 512 MB is suggested. Users can download the java.opts and paste it in the matlab root directory, or follow this  website : Mathwork Answers

### Image Scope by Aperio
Image Scanscope is our previous used method, which is a product of Aperio: http://www.aperio.com/healthcare/eslide/view. This software contains an Active X controller name TIFFcomp which allows for manipulating of WSI images (panning, zooming, etc.). eeDAP uses TIFF comp to extract the ROI’s from the WSI images. The reason we chose a new method is Image Scanscope could only works in 32 bit Matlab.

### Matlab Compiler Runtime Libraries
The precompiled stand-alone eeDAP application requires that the Matlab compiler runtime (MCR) library be installed. Which works on Windows and Linux, but it does not require any Matlab license or libraries. 

**The MCR library must be the same version as was used to create the stand-alone application.** 

Installer can be found at:
  * possible local folder: C:Program Files (x86)MATLAB2013atoolboxcompilerdeploywin
  * internet: http://www.mathworks.com/products/compiler/mcr/
  * internet: http://medviso.com/download/mcrinstaller
Installer will create a folder like: C:Program Files (x86)MATLABMATLAB CompilerRuntimev91


 
## Input File
All Input files for this program have the extension .dapsi. Two sample files have been provided for instructional purposes. They can be located under the “eeDAP→Sample_Input_Files”. In the following, we use Phantom_Test.dapsi to illustrate our discussion. An input file has three sections: Header, Study Settings, and Body. The Header includes free text that describes
the experiment and formatted text that specifies global variables. The Study Settings are just the setting for the following experiment. The Body is a list of ROIs and corresponding tasks.

### Input File Header
The Header is all the text before the line containing “SETTINGS”.
Refer to the figure on the previous page which shows the input file being edited in a plain text editor.

Header outlines the author, experimental setup, date, time, description of the experiment, hardware (camera, scanner, & microscope)

### Input File Study Settings
The input file Study Settings begins with “SETTINGS”.

**Study Settings include:**

 * NUMBER_OF_WSI: Number of WSI image in the study.
 * wsi_slot_1: WSI image saving directory and name.
 * rgb_lut_slot_1 : International Color Consortium file directory and name.
 * label_pos: Direction of the glass slide in microscope stage.
[FIGURE]Sit in front of microscope eyepiece, the glass slide label clock position
 * reticleID: Reticle used in study
 * cam_kind: Kind of camera
 * cam_format: Camera image format.
 * cam_pixel_size: Camera pixel size
 * mag_cam: Magnification between camera and eyepiece
 * mag_lres: Low magnification registration lens
 * mag_hres: Low magnification registration lens
 * scan_scale: WSI image scan scale
 * stage_label: Stage name
 * BG_Color_RGB: GUI back ground color (3 color channels)
 * FG_Color_RGB: GUI front ground color (3 color channels)
 * AxesBG_Color_RGB: Axes color (3 color channels)
 * FontSize: GUI font size
 * saveimages: Study image saving options
 * taskorder: Controls the order of the tasks

### Input File Body:
**List of ROIs and Corresponding Tasks**

The input file Body begins with the line containing “Body” and follows with a line of column labels. The first two tasks should be "start" and "finish". Technician users should not edit these tasks. Each line below defines one task. For most tasks there are nine (9) columns identifying the ROI and task.

Default Task Input Columns:

##### A. Task Instructions

**Task Name (String):** Name for each task, user should choose one task from task list.
**Task ID (String):** Identification number of the task independent from the order that they are presented

Task Order (Int): 

  1. If the value of “taskorder” defined in the Header is set to “1”: User should set task order at here starting from 1 without repeat.
  2. If the value of “taskorder” defined in the Header is set to “0”: User should set task order for all tasks as -1.
Slot (Int) : Specifies the stage slot for the task. This, consequently, specifies the glass slide for the task based on the header information.

##### B. Input Variables
 * **ROI_X (Int):** WSI ROI center pixel position in X direction.
 * **ROI_Y (Int):** WSI ROI center pixel position in Y direction.
 * **ROI_W (Int):** Pixel width of the ROI.
 * **ROI_H (Int):** Pixel height of the ROI.
 * **Q_Text (String):** This field contains the question (free text) displayed to the reader.
__*Do not use commas here or the input file format will be corrupt.*__

 **Default Task Input format:** Each line defines one task, use comma to separate input columns.
 
 * Task Name, Task ID, Task Order,Slot, ROI_X, ROI_Y, ROI_W, ROI_H,Q_Text

**Other Task Input Columns:** Some special tasks has different input columns

 * mitotic_train: padding 8 more columns for expert checkbox result (1: checked; 0: not checked), 1 more column for rating result at end of Default Task Input Columns.
 * checkMof4, radio1of4: padding 4 more columns to define 4 opitions at end of Default Task Input Columns.
 * get_WSI_position: Do not have Slot, ROI_X, and ROI_Y columns.


#### Editing Input File Body
The Body of an input file is editable by a spreadsheet editor such as Excel.

**Editing and Opening an Input File in Excel:**

  1. Open Excel, double check Excel’s open dialogue “all files is selected”
  2. Navigate to eeDAP→Sample_Input_Files→Phantom_Test
  3. Open "Phantom_Test.dapsi"
  4. "Text Import Wizard" will open automatically
  5. Select the “Delimited” option and click “Next”.
  6. Find "Delmiters", and select "Comma" in this case (Figure 1 )
  7.Select "Finish" not "Next"
  8. The file will open in Excel automatically
  9. Edit what is necessary for this case
  10. Once Complete, click "Save As" a ".CSV" file which is plain text with comma separated variables 

#### WSI Formats
Currently three WSI formats are accepted:
 * .svs
 * .ndip
 * .tiff

 
## Output File
An “Output_Files” folder will be created in the folder where the input file is located. eeDAP writes to this folder the for experiment output files (file extension .dapso). The naming convention is “Mode.ReaderName.Date .InputFileRootName.dapso”. 

eeDAP also writes to a subfolder (name similar to output file) images captured by the microscope’s camera and WSI depending on the setting of "saveimages" in input file . The images captured are taken when the task is completed, and the Administrator selects the “Next” button, advancing to the next task. The captured images provide further opportunities for verification of registration and other considerations.

eeDAP Output files are very similar in appearance to input files. They are comma delimited and have a Header (mostly free-text) and Body (comma-separated variables). 
Refer to the Input File section for basics on the content of the Output file and instructions for opening and editing the Output file. Once this file is open the header will be displayed. Much of this information should be repetitive from the input file’s header.

**The main differences between the Input file and the Output file are as follows:**

 *  The Header begins with the Output file filename, which specifies the reading mode, reader name, date, time and the input file name
 * The Body section
    * "start" task: record study mode and readerID.
    * "finish" task: not change.
    * study tasks: keep input contains in input file and additional column for the task duration (amount of time the reader spent on each task in recorded in seconds) and some other columns related to the reader’s answers (different for different kinds of task).

----
 
# WorkFlow
Guidelines of eeDAP in more detail.

## eeDAP Administrator Input Screen Window
**Select Input File:** In the first box the admin selects the input file containing the tasks; see the “Input File” section for formatting of this file. This input file is selected using the “Browse” button. Once chosen, the header of the file is displayed in “Header text” box. 

**Extract ROIs:** Selecting “Extract ROIs” button will extract the experiment ROI’s from the WSI images. Extracting ROI’s may take a few minutes depending on the size of the experiment and the computer capabilities.

**Testing Mode:** The drop down menu (Testing Mode) allows for the administrator to choose either the Digital or MicroRT reading mode. 

  * The Digital mode allows for the evaluation of ROI’s identified and extracted from a whole slide Image. 
  * The MicroRT mode provides a real-time (RT) view of the same ROI’s through the optics of an adjoining microscope.Furthermore, the administrator is able to track a reader’s progress during MicroRT mode; a camera provides the administrator with the reader’s field of view (FOV) and the corresponding WSI ROI for comparison.
     * **Serial Port Configuration:** Set the COM port connection for the microscope stage controller. To specify the correct COM port, open the PC’s control panel then open Device Manager and expanded the Ports.
     * **Camera Configeration:** Camera configuration should be completed prior to running a study (see camera set-up.) 
     
#### Potential Errors at the Admin Input Screen
 * Once an input file is selected, clicking "extract ROIs" will integrate the settings of the input file into the system. This can cause several errors if the input file is not configured correctly or does not match the hardware system:
    * _No matching WSI, JavaException Java Imaging Library:_ a javaexception error will occur if a WSI matching the specifications in the input file cannot be accessed. Verify the name and location of the WSI matching that of the input file.
    * _Missing stage, Stage Error:_ If the stage specified in the input file is not the one connected to the system, an error message will display.
    * _Incorrect Camera, ImageAcq Error:_ If the camera specified in the input file is not the one connected to the system, an error message from  the Image Acquisition Toolbox will occur requesting the installation of the required support package for the camera. This error may occur even if the required toolbox is installed as it is a mis-match between the expected hardware and that of the system. 
    * _Imaq Color Error:_ If the light path to the camera is blocked upon initializing of the stage, then an error will occur as not enough signal is being received by the camear. Close all windows, clear any obstructions from the light path, and re-start the software.

**NOTE: If any error occurs at any point in operation, close all active windows and quit the software before attempting to resolve the issue and re-run the study.**

##MicroRT Registration
Before data collection in MicroRT mode, the glass slides must be registered to the corresponding WSIs. After registration, the ROIs viewed through the microscope eyepiece in  MicroRT mode will be the same as those extracted from the WSI in Digital mode.


### Slide Registration Window
When the MicroRT mode is selected the Slide Registration window will open. The microscope camera will also engage, and a video preview window will appear. In this step the Administrator verifies and registers the glass slides to the corresponding WSIs. This ensures that the reader’s FOV in MicroRT will be the same as the ROI presented in the Digital mode. Refer to the “MicroRT Registration” section for details.

#### Semi-Automated Registration
Verify the glass slide’s label corresponds to the WSI presented in that slot of the motorized stage, also verify that the video preview window and lens has been launched.
Use the joystick to control the microscope stage. Navigate to a non-homogenous area of the slide, such as the end of the tissue or a unique feature in the tissue. Good and Bad features are displayed below

Unique Locations
Here are a few examples of what selecting a unique location means:
Not Unique Not Unique Enough or Centered

#### Low Resolution Registration

 1. After finding the unique desired area, press "Take Stage Position 1"
 2. Click the same position in the WSI thumb image
 3. Press "Take WSI Position" to start registration
 4. Check the registration result in Registration Position 1 window
 5. Decide whether satisfied the registration. If yes press "Registration is Good!" to	continue. If not, press "Repeat the registration!" to redo registration for this position
 6. Repeat process twice for 2 other positions “Load last calibration" button can be used to skip low resolution registration

#### High Resolution Registration

  1. Change lens to high resolution registration's setting (Digital image is a zoomed up interface of the low resolution registration and WSI image may not be focused well)
  2. After completing the low resolution registration, press "Load last calibration" to get into high
  resolution registration. If users decide to use "Load last calibration" the stage will move the glass slide to the previous experiment's position.
  3. Press "GOTO position 1" to move stage to first low resolution registration position
  4. Similar as low resolution registration part, click WSI image for related area for high resolution registration.
  5. Repeat steps 3, 4 twice for two other positions

**Note: User could use "Finished Registration" button to skip High Resolution Registration. (Not Recommended for first registration with a new-setup)**
 
#### Manual Registration
When automated registration fails for a slide, manual registration process may be necessary. This method requires the Administrator to identify three registration points and find them in the WSI and the glass slide.

#### Selecting WSI points:
  1. Select points that have unique features in non-homogenous areas of the WSI (Remember to maximize the distance between the registration points) (Figure 1)
  2. Administrator will input the corresponding pairs of x,y coordinates in the Registration window: the x,y coordinates in the WSI and the x,y coordinates on the glass slide.

##### Determining an x,y coordinate in the WSI:
1. Open the WSI file in Aperio’s ImageScope
2. Select the “Extract Region” tool in ImageScope
3. Pan over the image and note that the current x,y coordinates of the cursor are displayed at the bottom of the window (Figure 2)
4. Identify a registration point and record the x,y coordinate in the Registration window to determine the corresponding x,y coordinate on the glass slide.
5. Using the joystick to control the microscope’s motorized stage, locate the same point selected in the WSI. It is useful to have a reticle with cross hairs at the center.
6. If you do not have a reticle with cross hairs, you can use the Video Preview image to center the registration point.
7. Press “Take position 1”, this fills in the glass slide coordinates.
8. Once the x,y coordinates have been recorded for a registration points, press “Register ROI” (This may take a few minutes to execute)
9. Repeat this process twice more locating and registering Points 2 and 3
10. Repeat this procedure for all slides loaded into slots 1-8 and hit “done” button.

#### Offset: Register Eyepiece and Camera Window
There is offset between camera image and microscope eyepiece. User can do registration of the camera image with eyepiece image in this section.

## GUI Welcome Page Window
The Administrator will enter the reader’s name or unique identifier and then proceed by clicking on the “Next” button.

## Experiment Interface
Once you input the reader's ID, the evaluation tasks will begin when the ROI Image Presentation Screen opens. It is presented in a fashion identical to the Digital mode experiment. The Administrator is expected to read the tasks to the reader and record the responses of the Reader so that the Reader may stay engaged with the microscope. Please refer to the section on “Tasks Instructions”.

### Preview with Cross-Hairs Window
In MicroRT mode, users can preview with Cross-Hairs window and show the camera's live microscope image for the administrator view and registration between WSI and camera image

## Thank You Window
In conclusion of the last task, responses are saved in the output file. Please refer to the “Output File” section

### Directory Structure
A typical eeDAP installation will have the following structure. This is a sample structure of where your results/data will be stored.

 
##### Stage and Camera Control Utility Functions
There is another stand-alone application (individual software) "Camera_stage_review.exe", which could run the test and control the camera, microscope, and stage outside of the eeDAP file. It has the following features:
1. Take a picture and save it to a file.
2. Get stage position coordinates.
3. Move to stage position coordinates.

##### Camera Stage Review Window
Take image button User could use this button to take image of the current camera review. If the user has chosen stage control system, the default image name has stage position information. Otherwise, the default name is in format "cam_+number". User could also edit the image name and saving directory.
##### Choose System 
User could choose the working system here. Without choosing a system "Stage current position" and "Stage destination position" will be disabled. But the user could still use "Take image" button to get camera image

##### Get Stage Position 
Get current stage positions and display them in part 4

##### Current Stage Position
When user clicks "Get position", "Move stage" or "Take image" buttons, current stage position will update to here

##### Move Stage
Move the stage to the position that user input in part 6. This button only enables when user inputs both X and Y position in part 6 eeDAP 


# Study Essentials


----

# Github website:
### https://github.com/DIDSR/eeDAP 
