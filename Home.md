
<img width="256" height="256" alt="robo 256x256" src="https://github.com/user-attachments/assets/2c7c9479-85f6-4ce4-a84e-6701389fef01" /> 

## Contents
* [Introduction](#Introduction)
* [Installation](#Installation)
* [Guide](#Guide)
* [Settings](#Settings)
* [Issues](#Issues)
* [Modifications](#Modifications)
* [Troubleshooting](#Troubleshooting)

## Introduction

This document will detail using Feed-O-Tron for managing media changes of cell culturing plates. The software was developed to use a Liconic Incubator, two Zebra barcode scanners (one handheld, one attached in a fixed position), and a generic computer with audio cues. In cell culturing, the actual media change is not expensive, however the process of finding, sanitizing, and moving into an appropriate hood or chamber is costly. This system is designed to assign plates to a certain group, and those groups are tied to certain days of the week. A user will request the days plates that need to have their media changed, and the process will begin by sorting the plates by media and patient in order to minimize contamination.

## Installation

All Feed-O-Tron installation packages will be located [here, link to follow]. Currently, upgrading should occur seamlessly by uninstalling older versions and installing newer version. All inventory data is stored under `<[User] / AppData / Roaming / Ohio State Iowa collab / Feed-O-Tron>`. 

To install the package, simply run the *.msi file and follow the instructions. 

## Guide
When starting Feed-O-Tron the first time, you should have a clear table as displayed here:
<img width="894" height="619" alt="image" src="https://github.com/user-attachments/assets/ff75bc69-5813-4e2d-a920-1707c56c4536" />


A user will need to add plates into the system before performing any feeding operations. This is accomplished using the handheld barcode reader. Simply point the scanner at the barcode on the plate and press the trigger. If performed correctly, a dialog box will pop up displaying entry information as shown here:

<img width="488" height="331" alt="image" src="https://github.com/user-attachments/assets/7b13953a-8671-4721-9294-45d8b31b5d27" />

This dialog will populate the day of origination, barcode, patient id, group, passage, clone, and type of media used for this plate. Some of these options will have defaults, such as the Group defaulting to the day of the week when the scanner was clicked. Once all information as been entered, simply press `Ok` and use the barcode scanner for any additional plate(s) to be added to the system.

> [!NOTE]
> If you are unsure if a plate was scanned, feel free to scan the same plate multiple times. Once information has been provided, the plate will only be added to the list if required.

Once complete, the plates are *known* to the system but not stored. To store these plates, press the `Add Plates` button and place each plate onto the transfer station. After the plate has left and the transfer station has moved to the front, place the next plate and repeat.

If a user needs to perform a feeding or imaging operation on a collection of plates, the user will need to select the plates, choose the operation type, and then press `Begin Operation`.

### Selecting plates:
Multiple methods can be used for selecting plates. The table can be filtered using the `Show Patient ID` or by `Show Group`. 
The user can select plates using the following options:
* `Select All Plates` will select all currently visible plates in the table.
* `Select Today's Plates` will find all plates associated with the group that contains the current day. 
* The user can select each plate using a single click on the row with the desired plate, or they can drag and select multiple rows.

### Feeding / Imaging plates:
Once you begin the operation, the system will return a number of plates equal to the plate workspace based on type of media used and by patient. The default value is 6 for Feeding, and 2 for Imaging. Once the operation has completed, place all plates in any order back onto the transfer station for storage. Once all plates have returned, the next set of plates will be discharged.

Since the user will have their hands inside the glove box performing the feeding, they will need to rely on auditory queues for each step. Here is a listing of the auditory sounds:

```
[Media type] - make sure the correct media is placed inside the chamber.
  [New patient] - make sure that the disposable tips have been changed.
    [Populate workspace] - alert to begin placing plates into workspace
    for all plates with patient and media combination
      for each plate for a patient less than number of maximum plates in workspace
        [Take plate] - remove plate on transfer station
      [Begin Operation] - begin feeding / imaging
      [Clear Workspace] - return all plates
      for each plate in workspace
        [Return Plate] - place plate onto transfer station
    [Patient Complete] - finished this patient and media combination
```  

> [Note]
> If the user needs to take a break, this can occur at the beginning of a new patient. Do not remove the plate, just let it sit on the transfer station. After 30s, the plate will be stored back into the incubator. The user can resume by pressing the play button under system.

### Retiring plates:
Once it is no longer necessary to track a plate, this plate can be retired by selecting the plate in the table, and pressing the 'Retire Plates' button. Each plate will be spit out one at a time

## Settings
The software is setup by default to perform as follows:
* Two types of media are used. These are 3DRDM with RA, and 3DRDM without RA.
* Two groups are available. The first group is MWF which represents Monday, Wednesday, and Friday. The second group is TRS which represents Tuesday, Thursday, and Saturday.
* Two operations are available. These are Feeding, and Imaging. 

Sounds can be changed out under the 'Sounds' directory. The hierarchy is as follows:
```
[Identifying name]
  [Media]
    3drdm_with_ra.mp3
    3drdm_without_ra.mp3
  begin_operation.mp3
  clear_workspace.mp3
  new_patient.mp3
  patient_complete.mp3
  pausing.mp3
  plate-arrival.mp3
  plate-departure.mp3
  populate_workspace.mp3
  return_plate.mp3
  take_plate.mp3
```

Any file missing will not play an auditory queue, but could have a delay. These delays were intended to provide a buffer when hearing the playback. Otherwise all audio calls are asynchronously played.

## Issues

Issues are a way for checking if plates satisfy or do not satisfy a certain issue. Currently two issues are provided:
- Checking for media changing after a certain number of days.
- Checking that a plate has been fed within 3 days.

These issues can be modified under `Configuration -> Issues`. 

The user can highlight any detected issues using the `Find Issues` button. All found issues will be highlight yellow. Alternatively, the user can check the `Show Issues only` which will only show rows with problems.

## Modifications

The user can modify portions of the system. Notes will be provided if the operations are *invasive*. The different parts of the system will be outlined below:

### Groups

**Groups** allow a user to customize when a plate is scheduled to be fed. Groups can be added and retired using the `Configuration -> Groups` menu option. 

Once a group has been retired, the visibility will be hidden so a user will need to recreate a similar group. 

> [!CAUTION]
> Groups should only be retired once all plates using that group have been retired. 

### Media

The **Media** options can be viewed under `Configuration -> Settings`. New media can be added with `Add media` option, or retired. Media will require a name, and an audio file that will be used for playback. For more information about any audio settings, please refer to [Audio](#Audio) for more information.

### Operations

Feed-O-Tron comes with two operations; one is for feeding, and the other is for imaging. By default, the *feeding* operation will use the default number of plates in a workspace, and will display either the last time the plate was fed or when the plate was added. This is referred to as `Preceding Behavior`. Currently *Inclusive* refers to checking the most recent between the operation and added. 

The *imaging* operation has a maximum of two plates in the workspace, which mirrors the number of CellX positions available. This number can be adjust in the future. The imaging operation uses the behavior *Exclusive*, where comparisons are only performed on the operation. 

The column name (or Heading) will be displayed in the main plate table if the `Display last captured` option is checked.

### Audio

Two main audio settings are available. The first is which device to use as default. If there are multiple audio outputs on the system, select which one should be used. This could be connected headphones, bluetooth speakers, etc. 

The second is a sound grouping. The sound grouping is just a collection of audio files that will be used. For instance, if the `No Sound` option is chosen one would see that no audio files are provided. The sound files can be customized as well by creating a new directory under <Program Files \ Ohio State Iowa collab \ FeedOTron \ Sounds>. 

> [!NOTE]
> If the sound files for a particular event do not exist, nothing will be played.

## Troubleshooting

> [!NOTE]
> The Liconic incubator takes roughly 12-15s to retrieve or to store a single plate. Before stopping or failing, make sure to wait a period of time!

Here is a list of issues a user could encounter and how to handle the scenario:
* Barcode scanner beeps five times.
This is a validation check that the barcode scanned was found in the inventory. If adding, please scan again. If returning plates, this will indicate that the plate was not part of the operation and will not be returned.

* Plates outside the incubator with no way to store.
This problem can occur if an operation was aborted. The preferred method for handling this problem is to scan the barcode with the barcode reader, and this will allow you to `Add Plates` to store. The user will not be prompted with a dialog to enter information.