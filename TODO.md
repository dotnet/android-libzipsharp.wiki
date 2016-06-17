* Add support for streams in [ZipArchive.AddEntry](https://github.com/grendello/LibZipSharp/blob/master/ZipArchive.cs)
* Add support for writing extra fields [UnixPlatformServices.WriteExtraFields](https://github.com/grendello/LibZipSharp/blob/master/UnixPlatformServices.cs#L281)
* Add support for extracting special files [UnixPlatformServices.ExtractSpecialFile](https://github.com/grendello/LibZipSharp/blob/master/UnixPlatformServices.cs#L395)
* Add support for storing/reading symbolic links (they are stored in ZIPs in a special way, as a stored file whose contents is the pointed-to file)
* Implement Windows platform support ([@dellis1972](https://github.com/dellis1972) is working on it)
* Implement support for more Unix-specific extra fields