Plugins are a way to add custom [components](Components) that provide support for new features or augment existing ones. They are loaded from the `plugins` directory, or via the `--plugin` command-line option.

A plugin is generally packed as a ZIP file, storing a DLL file with the same bare name as the archive (when loaded from the `plugins` directory, it may also be unzipped and loaded as a directory inside `plugins`). The DLL file should be a .NET assembly containing the component types that should be loaded and instantiated. Hence a plugin should reference the `IS4.SFI` assembly, otherwise no component will be loaded.

All public types in the plugin assembly are browsed to see if they can be used as a component. In addition, types forwarded to other assemblies (as indicated by [`[assembly: TypeForwardedTo]`](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.typeforwardedtoattribute?view=net-7.0)) are also taken into account.

### Component types

In order for a type to be loaded as a component, it should implement an interface based on one of the [component collections](Components#collections). This type can be determined via the `about` command. By default, the expected interfaces are:

* `IS4.SFI.Services.IEntityAnalyzer<T>` ‒ for the `analyzer` collection, able to analyze entities of type `T`.
* `IS4.SFI.Formats.IBinaryFileFormat` ‒ for the `data-format` collection, used by the data analyzer.
* `IS4.SFI.Formats.IXmlDocumentFormat` ‒ for the `xml-format` collection, used by the XML analyzer.
* `IS4.SFI.Services.IDataHashAlgorithm` ‒ for the `data-hash` collection, used by the data analyzer (also mirrored in `pixel-hash`).
* `IS4.SFI.Services.IFileHashAlgorithm` ‒ for the `file-hash` collection, used by the file analyzer.
* `IS4.SFI.Services.IContainerAnalyzerProvider` ‒ for the `container-format` collection to analyze complex node structures.
* `IS4.SFI.Services.IObjectHashAlgorithm<System.Drawing.Image>` ‒ for the `image-hash` collection, used by the image analyzer.

A type can implement all of these interfaces, in which casae it will be instantiated only once and added to all supported collections. In addition to that, a type may also implement `IEnumerable<T>` or `IAsyncEnumerable<T>` where `T` matches one of the already recognized types, in which case it is instantiated and enumerated to obtain the final components.

### Construction

When such a type is encountered, dependency injection is used to select the appropriate constructor. These services are provided, distinguished by their type:
* `Inspector` – the inspector instance that is loading the plugin,
* `ILogger` – an instance used for logging messages,
* `IDirectoryInfo` – the directory where the main assembly of the plugin is
located.

### Plugin sources

Via the `--plugin` option, a plugin may be loaded from a multitude of sources, including paths or URIs. It is also possible to load a plugin from NuGet using the <code>nuget:*id*/*version*</code> syntax (*version* is optional), which will also pull all its dependencies if needed. To load official SFI components, it is possible to use `sfi:`, for example `sfi:formats.images`, which is the same as `nuget:is4.sfi.formats.images`.