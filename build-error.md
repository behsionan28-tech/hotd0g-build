# CI build failure log

run: 49224755473
sha: 4f0fac3cb5974e977c2117dd80adaa497e35a14b

```
xcodebuild: error: Unable to read project 'hotd0g.xcodeproj'.
```

## last 300 lines
```
Command line invocation:
    /Applications/Xcode_26.6.app/Contents/Developer/usr/bin/xcodebuild -project hotd0g.xcodeproj -scheme hotd0g -configuration Release -sdk iphoneos -derivedDataPath build CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY= CODE_SIGNING_REQUIRED=NO DEVELOPMENT_TEAM= build

Build settings from command line:
    CODE_SIGN_IDENTITY = 
    CODE_SIGNING_ALLOWED = NO
    CODE_SIGNING_REQUIRED = NO
    DEVELOPMENT_TEAM = 
    SDKROOT = iphoneos26.5

2026-12-14 06:09:19.990 xcodebuild[1277:7247] Writing error result bundle to /var/folders/jn/h2s6tv791h76hrvb66f711gm0000gn/T/ResultBundle_2026-14-12_06-09-0019.xcresult
xcodebuild: error: Unable to read project 'hotd0g.xcodeproj'.
	Reason: The project ‘hotd0g’ cannot be opened because it is in a future Xcode project file format (110). Adjust the project format using a compatible version of Xcode to allow it to be opened by this version of Xcode.


```
