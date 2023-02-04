Welcome to the ultimate_tex wiki! This wiki covers how to use the Ultimate Tex application and ultimate_tex_cli program as well as more advanced information for how to get the best quality and performance from texture conversions.

## File Types
- **Nutexb** - Smash Ultimate texture files used for models. These textures can be 2D, 3D, or cube maps with support for mipmapping. The image data can be compressed or uncompressed. Image data is swizzled for better performance, so the image data must be converted to a usable layout before using it.
- **Bntx** - Smash Ultimate texture files used for UI textures. These textures have similar capabilities to nutexb files and are also swizzled.
- **DDS** - Direct Draw Surface (DDS) is a texture file type used for storing texture data for game development. DDS files can conveniently store the same types of image data formats as nutexb and bntx files as well as mipmaps and array layers for cube maps. Converting nutexb or bntx to and from DDS is a lossless operation as long as the image format does not change. Not all image editing programs can read and write DDS files, so it may be necessary to convert DDS files to a more readable format like TIFF first for editing.
- **PNG** - A common format for storing 2D RGBA images. PNG compression is lossless, so reading and saving the image multiple times will not degrade the quality. Some tools will expect textures to be in the PNG format. Image editing applications will often interpret the PNG alpha channel as transparency, which may not always be desirable.
- **TIFF** - Another commonly supported format for storing 2D RGBA images with optional lossless compression. TIFF files may cause fewer unexpected issues with alpha channels in image editing programs, but this will depend on the program. 
 
## Image Formats
Most textures should use BC7Unorm or BC7Srgb since these provide the highest quality for compressed RGBA data. Uncompressed formats like R8G8B8A8Srgb are lossless and avoid compression artifacts for textures with fine detail like text or UI elements. Textures that store color data like col, dif, or emi maps should use formats ending in "Srgb". Textures that do not store color data like prm or nor maps should use formats ending in "Unorm". Specular and irradiance cube maps will give more accurate lighting when using HDR formats like BC6Ufloat. The ultimate_tex_cli program uses case sensitive checks for these format names.

| Format | Description | Compressed |
| --- | --- | --- |
| R8Unorm | Single channel 8-bit unsigned| :x: |
| R8G8B8A8Unorm | RGBA 8-bit unsigned linear | :x: |
| R8G8B8A8Srgb | RGBA 8-bit unsigned color| :x: |
| R32G32B32A32Float | RGBA 32-bit floating point (HDR) | :x: |
| B8G8R8A8Unorm | BGRA 8-bit unsigned linear | :x: |
| B8G8R8A8Srgb | BGRA 8-bit unsigned color | :x: |
| BC1Unorm | RGB linear with 1-bit alpha | :heavy_check_mark: |
| BC1Srgb | RGB color with 1-bit alpha | :heavy_check_mark: |
| BC2Unorm | RGB linear with 4-bit alpha | :heavy_check_mark: |
| BC2Srgb | RGB color with 4-bit alpha | :heavy_check_mark: |
| BC3Unorm | RGBA linear color + alpha | :heavy_check_mark: |
| BC3Srgb | RGBA color + alpha | :heavy_check_mark: |
| BC4Unorm | Single channel grayscale unsigned | :heavy_check_mark: |
| BC4Snorm | Single channel grayscale signed| :heavy_check_mark: |
| BC5Unorm | RG two channel unsigned | :heavy_check_mark: |
| BC5Snorm | RG two channel signed | :heavy_check_mark: |
| BC6Ufloat | RGB unsigned floating point (HDR) | :heavy_check_mark: |
| BC6Sfloat | RBG signed floating point (HDR) | :heavy_check_mark: |
| BC7Unorm | RGBA linear color + alpha | :heavy_check_mark: |
| BC7Srgb | RGBA color + alpha | :heavy_check_mark: |