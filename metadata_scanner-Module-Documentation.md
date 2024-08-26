# metadata_scanner Documentation

## Table of Contents
- [Overview](#overview)
- [Dependencies](#dependencies)
- [Configuration](#config)
- [Class ImageScanner](#class-imagescanner)
  - [Constructor](#constructor)
  - [Parameters](#parameters)
  - [Methods](#methods)
- [Class VideoScanner](#class-videoscanner)
  - [Constructor](#constructor)
  - [Parameters](#parameters)
  - [Methods](#methods)
- [Class AudioScanner](#class-audioscanner)
  - [Constructor](#constructor)
  - [Parameters](#parameters)
  - [Methods](#methods)
- [Class OtherScanner](#class-otherscanner)
  - [Constructor](#constructor)
  - [Parameters](#parameters)
  - [Methods](#methods)
- [Usage](#usage)
- [Notes](#notes)

## Overview
Module `metadata_scanner` is made to get information about files from their metadata. Mostly it tries to identify device and OS where that file was created, but has possibility to identify more of other data. It consists from different classes for specific media types.

## Dependencies
_All libraries will be installed by [`installer`](https://github.com/NagisaS8/Duck_Console/wiki/installer-Module-Documentation) module_
* `exifread` mainly used for reading image metadata
* `config` contains configuration for this module
* `mutagen` used to read audio metadata
* `moviepy` used to read video metadata
* `datetime` built in library for time processes
* `os` helps to find and change directories

## Config
* `GOOGLEMAPS_TEMPLATE_URL` The base for googlemaps url if location was found it is possible to generate it
* `WINDOWS_RELATED_EXTENSIONS` Used to identify Windows OS by file extension
* `LINUX_RELATED_EXTENSIONS` Used to identify Linux OS by file extension

## Class `ImageScanner`
### Constructor
```python
ImageScanner()
```

### Parametrs
No Parametrs needed.

### Methods
* `set_path(self, path: int)` sets the path of the image that needs to be scanned.
* `scan(self)` performs scanning operation.
* `get_result(self) -> dict` returns raw data from scan.
* `_convert_to_degrees(self, value) -> float` Helper method, converts exif coordinates to degrees.
* `try_get_location(self) -> bool` Attempts to get location from scan results. If attempt is successful returns True else False. The possible result is stored in `self.loc_url` variable.
* `format_data(self) -> dict` Returns fromated result data.

## Class `VideoScanner`
### Constructor
```python
VideoScanner()
```

### Parametrs
No Parametrs needed.

### Methods
* `set_path(self, path: int)` sets the path of the image that needs to be scanned.
* `scan(self)` performs scanning operation.
* `get_result(self) -> dict` returns raw data from scan.
* `format_data(self) -> dict` Returns fromated result data.

## Class `AudioScanner`
### Constructor
```python
AudioScanner()
```

### Parametrs
No Parametrs needed.

### Methods
* `set_path(self, path: int)` sets the path of the image that needs to be scanned.
* `scan(self) -> dict` performs scanning operation.
* `get_result(self) -> dict` returns raw data from scan.
* `format_data(self) -> dict` Returns fromated result data.

## Class `OtherScanner`
### Constructor
```python
OtherScanner()
```

### Parametrs
No Parametrs needed.

### Methods
* `set_path(self, path: int)` sets the path of the image that needs to be scanned.
* `scan(self) -> dict` performs scanning operation.
* `get_result(self)  -> dict` returns raw data from scan.
* `_try_identify_os() -> str` trys to identify os where file was created based on extension.
* `format_data(self) -> dict` Returns fromated result data.

## Usage
Here is basic example of usage of this module:
```python
# For Image
image_scanner = ImageScanner()
image_scanner.set_path(r"path\to\image")
image_scanner.scan()
formatted_image_data = image_scanner.format_data()
print(formatted_image_data)

# For Video
video_scanner = VideoScanner()
video_scanner.set_path(r"path\to\video")
video_scanner.scan()
formatted_video_data = video_scanner.format_data()
print(formatted_video_data)

# For Audio
audio_scanner = AudioScanner()
audio_scanner.set_path(r"path\to\audio")
audio_scanner.scan()
formatted_audio_data = audio_scanner.format_data()
print(formatted_audio_data)


# For Other files
other_scanner = OtherScanner()
other_scanner.set_path(r"path\to\other\file")  # Change to your file path
try:
    other_scanner.scan()
    formatted_other_data = other_scanner.format_data()
    print("Other File Data:", formatted_other_data)
except FileNotFoundError as e:
    print(e)
```

## Notes
Scanner does not always provide exact information from scanning files. Mostly provides information about Device, Date of creation/modification, OS and possibly geolocation. Each class will return certain keys in formatted dict.

### Keys
Image Scanner:
* `Camera Make` Camera manufacturer
* `Camera Model` Camera Model
* `Date Taken` Date photo was taken
* `Exposure Time` Exposure Duration
* `Aperture` Aperture
* `ISO Speed` ISO sensitivity
* `GPS Latitude` (if possible) Latitude
* `GPS Longitude` (if possible) Longitude
* `Latitude Reference` (if possible) can be N or S
* `Longitude Reference` (if possible) can be E or W

Video Scanner:
* `Duration` Duration of the video
* `Resolution` Resolution
* `Frames Per Second` FPS

Audio Scanner:
* `Duration` Duration of the audio
* `Bitrate` Bitrate of the audio in kbps
* `Sample Rate` Sample rate in Hz
* `Channels` Channels count

Other Scanner:
* `Last Modified` Date of last modification

* `File Size` Size of the file
* `Operating System` OS. Can be `WINDOWS`, `LINUX` or `UNKNOWN`
