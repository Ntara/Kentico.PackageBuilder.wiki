# Introduction

The `Package Builder` export tool allows more finite control over the creation of Kentico module installation packages with command-line support for continuous integration environments.

# Installation

> **Important:**
The `PackageBuilder.exe` application must execute from the `bin` directory of a valid Kentico CMS installation. This allows the native module export to include all database objects, libraries, and file dependencies related to the specified module instance.

# Supported Kentico Distributions

Release binaries are available for all of the following platforms and .NET Frameworks:

## Kentico 9.0

[Package Builder](https://www.nuget.org/packages/Ntara.Kentico-9.0.PackageBuilder/)  for Kentico 9

  - *.NET Framework 4.5*
  - *.NET Framework 4.6*

**Kentico Resources:**

- [Creating Custom Modules](https://docs.kentico.com/k9/custom-development/creating-custom-modules)
- [Creating a Packageable Module](https://docs.kentico.com/k9/custom-development/creating-custom-modules/creating-installation-packages-for-modules/example-creating-a-packageable-module) (Recommended)

## Kentico 10.0

[Package Builder](https://www.nuget.org/packages/Ntara.Kentico-10.0.PackageBuilder/)  for Kentico 10

  - *.NET Framework 4.5*
  - *.NET Framework 4.6*

**Kentico Resources:**

- [Creating Custom Modules](https://docs.kentico.com/k10/custom-development/creating-custom-modules)
- [Creating a Packageable Module](https://docs.kentico.com/k10/custom-development/creating-custom-modules/creating-installation-packages-for-modules/example-creating-a-packageable-module) (Recommended)

# Key Features

- [Command-line Interface](Command-Arguments)
- [NuSpec Manifests](NuSpec-Manifests)
- [Property Tokens](NuSpec-Manifests#replacement-tokens)
- [Adding Additional Files](NuSpec-Manifests#including-additional-files)
- [Metadata Overrides](Command-Arguments#-metadata)
- [Alternate Output Directory](Command-Arguments#-output)
- [Versioning by Assembly Attribute](Package-Versioning#extracting-version-information-from-an-assembly-file)

# Licensing

Source code is made available under terms of the [MIT license](Licensing).