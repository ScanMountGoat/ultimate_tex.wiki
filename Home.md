Welcome to the ultimate_tex wiki! This wiki covers how to use the Ultimate Tex application and ultimate_tex_cli program as well as more advanced information for how to get the best quality and performance from texture conversions.

## File Types
- **Nutexb** - Smash Ultimate texture files used for models. These textures can be 2D, 3D, or cube maps with support for mipmapping. The image data can be compressed or uncompressed. Image data is swizzled for better performance, so the image data must be converted to a usable layout before using it.
- **Bntx** - Smash Ultimate texture files used for UI textures. These textures have similar capabilities to nutexb files and are also swizzled.
- **DDS** - Direct Draw Surface (DDS) is a texture file type used for storing texture data for game development. DDS files can conveniently store the same types of image data formats as nutexb and bntx files as well as mipmaps and array layers for cube maps. Converting nutexb or bntx to and from DDS is a lossless operation as long as the image format does not change. Not all image editing programs can read and write DDS files, so it may be necessary to convert DDS files to a more readable format like TIFF first for editing.
- **PNG** - A common format for storing 2D RGBA images. PNG compression is lossless, so reading and saving the image multiple times will not degrade the quality. Some tools will expect textures to be in the PNG format. Image editing applications will often interpret the PNG alpha channel as transparency, which may not always be desirable.
- **TIFF** - Another commonly supported format for storing 2D RGBA images with optional lossless compression. TIFF files may cause fewer unexpected issues with alpha channels in image editing programs, but this will depend on the program. 
 
## Image Formats

| Format | Description | Compressed |
| --- | --- | --- |
| R8Unorm | description | :x: |
| R8G8B8A8Unorm | description | :x: |
| R8G8B8A8Srgb | description | :x: |
| R32G32B32A32Float | description | :x: |
| B8G8R8A8Unorm | description | :x: |
| B8G8R8A8Srgb | description | :x: |
| BC1Unorm | description | :heavy_check_mark: |
| BC1Srgb | description | :heavy_check_mark: |
| BC2Unorm | description | :heavy_check_mark: |
| BC2Srgb | description | :heavy_check_mark: |
| BC3Unorm | description | :heavy_check_mark: |
| BC3Srgb | description | :heavy_check_mark: |
| BC4Unorm | description | :heavy_check_mark: |
| BC4Snorm | description | :heavy_check_mark: |
| BC5Unorm | description | :heavy_check_mark: |
| BC5Snorm | description | :heavy_check_mark: |
| BC6Ufloat | description | :heavy_check_mark: |
| BC6Sfloat | description | :heavy_check_mark: |
| BC7Unorm | description | :heavy_check_mark: |
| BC7Srgb | description | :heavy_check_mark: |