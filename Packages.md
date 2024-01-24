# Repositories

In it's most basic form, a repository is just a file named manifest.json.

## Repository structure

Below is the directory structure for the default Snapkg repository.

```
HTTPS://GITHUB.COM/ELFIN8ER/SNAPKG/tree/development/repositories/default
│   manifest.json
│
└───packages
    ├───snapkg
    │   │   manifest.json
    │   │
    │   └───blocks
    │       └───Snapkg
    │               blocks.xml
    │ ...
```

* **./manifest.json**

  - The repositoriy's manifest

* **./packages**

  - The packages that are included in the repository

## Repository Schema

Below is the schema for a repository's manifest (as of vers 0.1):

```

```

This schema allows one to store their packages in a separate location from the manifest.json file.


# Packages

A Snapkg package is a collection of (currently just) blocks, and lists that describe them.

## Package structure

Below is the directory structure for the Snapkg package.

```
./SNAPKG
│   manifest.json
│
└───blocks
    └───Snapkg
            blocks.xml
```

* **./SNAPKG/manifest.json**
  
  - The package's manifest
  - Describes the package

* **./SNAPKG/blocks/Snapkg/blocks.xml**
  
  - The package's blocks
  - This file can be located anywhere

## Package Schema

Below is the schema for a package's manifest (as of vers 0.1)

```
{
  schema: number;
  name: string;
  version: number;
  authors: {
    name: string;
    username: string;
    url: string;
  }[];
  sources: {
    blocks: {
      url: string;
      provides: {
        spec: string;
        category: string;
      }[];
    }[];
  };
}
```


* **schema**
  
  - The current version of the package's schema

* **name**
  
  - The name of the package

* **version**
  - The latest version of the package

* **authors**
  - A list of the authors of a package.

* **sources**
  - An array of the sources that the package provides.

# Author