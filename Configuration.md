# Configuration settings

### UseOverdrive

Attaches Overdrive to binary, Overdrive dylib must be placed at /etc/clutch/overdrive.dylib. This also acts as  a form of credit protection as the dylib will be renamed to your cracker name. Attempts at removing the dylib will crash the app


### CompressionLevel

Sets the compression level for zipping the IPA

### CrackerName

Cracker name used for renaming Overdrive dylib and generating IPA name

### RemoveMetadata/MetadataEmail

Patches the metadata with fake information

### ListWithDisplayName
Available options:
* YES (uses the application's display name for listing)
* NO (uses the application's folder name for listing)
* DIRECTORY (uses the application's container for listing) (eg. C320A08E-1295-4F40-8B4F-9D8A5634CE92)

### NumberBasedMenu

Shows a number based menu

### AddMinOS

Adds minimum OS version to IPA name (eg. Instadoge-v1.0-ttwj-iOS7.0-(Clutch-1.4).ipa)

### IPADirectory

Where the IPA files should be placed

Recommended locations:
* /User/Documents/Cracked (CrackAddict compatibility)
* /var/root/Documents/Cracked

### UseNativeZip

Uses zlib and minizip for compression, not recommended as it's significantly slower

