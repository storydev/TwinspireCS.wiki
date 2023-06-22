Resource Management exists as `ResourceManager` in the Application you create in `Program.cs`, like in the chapter "Getting Started".

To use the resource manager, we need to tell the application where resources are located. This is defined with the `AssetDirectory` property.

```cs
app.ResourceManager.AssetDirectory = "Data";
```

## Creating Packages
If you are writing data, we need to create packages. Packages are files that are created by `ResourceManager` and read later.

To create a package, we use the `CreatePackage` function.

```cs
var core = app.ResourceManager.CreatePackage("core.dat");
```

This requires a unique file name that would be located in the `AssetDirectory` defined above. This function returns us an integer which is the index we use to refer to the package.

To add resources, we use the `AddResource` method.

```cs
app.ResourceManager.AddResource(core, "MainFont", "PTSans-Regular.ttf");
```

Our `core` variable is used to determine which package we wish to add the resource to. We then specify the *unique* name of the resource that identifies it, followed by the file path of the resource to physically "compress" into our `core.dat` file. All identifiers MUST be unique. If more than one resource has the same identifier, an error will occur when trying to add the resource.

To finish, we write the data to the file.

```cs
app.ResourceManager.WriteAll(core);
```

We use the method, `WriteAll` and specify the package we want to write. This will generate headers and, allegedly, compressed data when .NET decides to work. Compression did work at some point but unsure the reason for it not working now. This will be checked but is not currently high priority.

Final example:

```cs
app.ResourceManager.AssetDirectory = "Data";
var core = app.ResourceManager.CreatePackage("core.dat");
app.ResourceManager.AddResource(core, "MainFont", "PTSans-Regular.ttf");
app.ResourceManager.WriteAll(core);
```

Ensure this is followed *AFTER* calling `InitAll` in `Application`.

## Reading Data
When reading data from existing files, instead of using the above method we use the method `ReadHeaders`.

```cs
app.ResourceManager.ReadHeaders("core.dat");
```

This reads the header data in the file and allows us to start loading in resources.

## Loading Data
Before we can use resources in the application, we must load them in first. How and when you perform this is up to you, but all the `Load*` methods are required to be called before using any of the `Get*` functions.

Except `LoadFont`, all `Load` methods requires the identifier you wish to load in. It must be an exact match to the resource added in the first method to load the file into memory correctly.

`LoadFont` takes not just an identifier, but a size and glyphs. Glyphs can be `null` or omitted from the parameters if a specific glyph selection is not needed. You can use images to load fonts and not just `ttf` fonts, but the size specified must match the size exported in the image file such that the file loaded by Raylib is not distorted.

You can also use `LoadGroup` to load in a group of resources by their given names. This can be useful when loading in levels requiring specific resources.

## Using Data
Once resources are loaded into memory, you can start using the `Get*` functions to retrieve this data and start rendering/using them according to your needs.

## Unloading Resources
Unloading is done automatically when `Application.Close()` is used at the end of the main entry point. Any resources managed outside of `ResourceManager` must be freed manually.

You can also `UnloadResources` if managing resources using `ResourceGroup` for better memory management.

## Temporary Images
If you are using Raylib to generate images that need to stick around for a long time, you can use the method `AddResourceImage` to temporarily allocate this data into the `ResourceManager`. This will then be automatically freed when the application closes like all other resources and allows the image to be retrieved using `GetImage` when required.