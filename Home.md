Since the aim of this project is to provide TCustomIniFile descendants for Android and Apple platforms on the model of TRegistyIniFile, check out Embarcadero's official docs for TCustomIniFile first if you're not familiar with it:

http://docwiki.embarcadero.com/Libraries/XE8/en/System.IniFiles.TCustomIniFile

In a nutshell, the interface is very simple and straightforward:

- Each value has an identifying 'key' that sits under a 'section'.
- The value is typed (can be a string, integer, double, date/time or binary blob), however when reading data, the interface will try and covert types if necessary. 
- When reading you specify a default value that will be returned if the section/key pair passed does not exist, or the stored value could not be converted to the desired type.

For convenience, the top-level unit of this project (CCR.PrefsIniFile.pas) provides a factory function for creating a TCustomIniFile instance applicable for the current platform; however, you can also use the Android and iOS/OS X implementations directly if you prefer (TAndroidPreferencesIniFile and TApplePreferencesIniFile, sitting in the CCR.PrefsIniFile.Android.pas and CCR.PrefsIniFile.Apple.pas units respectively).

**Important note:** reflecting the underlying APIs, both TAndroidPreferencesIniFile and TApplePreferencesIniFile are case sensitive with respect to section and key names.