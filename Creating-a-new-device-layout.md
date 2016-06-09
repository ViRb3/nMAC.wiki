If you have found the MAC layout information and know how to code in C#, you can create the device layout for nMAC yourself! I've tried my best to make the implementation as easy and fast as possible.

# Steps
There is a base abstract class `DeviceModel`. It has a number of members that must be overridden to implement a new MAC layout.  

1. **Check if we support the MAC file found on the device**  
Even if a user's device has its MAC file in the same location as your layout, the content might be different. Thus, it is very important that we match the whole file with what we have already tested.

  `Regex FileSyntax` - Can be used in the methods below to match `string` content. User-added new lines and spaces should be tolerated by this regex.    

  `bool CheckFile(byte[] content)` - takes the content of the MAC file as `byte[]` and returns whether the file is supported.  
  `bool CheckFile(string content)` - same as above, but an automatic conversion to a `string` is done first.

  You can override either of these two methods, depending on the way your MAC address is stored.

2. **Extract a MAC address in the form `AABBCCDDEEFF` from the MAC file**  
`string ExtractMACFromFile(byte[] content)` - returns MAC address as `string`.   
`string ExtractMACFromFile(string content)`

3. **Write a new MAC address in the above form to the MAC file**  
`void WriteMAC(ref byte[] content, string MAC)` - writes the `string` MAC address to the `byte[]` content of the MAC file.  
`void WriteMAC(ref string content, string MAC)`

4. **Add the newly created `DeviceModel` to the list in `MACFunctions/DetectDevice()`** 
 
***
Once finished and tested, please submit a pull request. I will try to review and accept it ASAP. Thanks!