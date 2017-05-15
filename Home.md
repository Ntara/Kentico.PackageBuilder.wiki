# Introduction

The `Package Builder` export tool allows more finite control over the creation of Kentico module installation packages with command-line support for continuous integration environments.

Release binaries are available for all of the following platforms and .NET Frameworks:

### Kentico 9.0
  - *.NET Framework 4.5*
  - *.NET Framework 4.6*

### Kentico 10.0
  - *.NET Framework 4.5*
  - *.NET Framework 4.6*

# Supported Features

- [Command-line Interface](Command-Arguments)
- [NuSpec Manifests](NuSpec-Manifests)
- [Property Tokens](NuSpec-Manifests#replacement-tokens)
- [Adding Additional Files](NuSpec-Manifests#including-additional-files)
- [Metadata Overrides](Command-Arguments#-metadata)
- [Alternate Output Directory](Command-Arguments#-output)
- [Versioning by Assembly Attribute](Package-Versioning#extracting-version-information-from-an-assembly-file)