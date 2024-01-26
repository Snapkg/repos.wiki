# Repositories

In its most basic form, a repository is just a file named manifest.json.

Snapkg currently has 3 official repositories:

| Name              | Link      | Description |
| :---------------- | :------: | ----: |
| **default**        | [repositories/default/index.json](https://github.com/elfin8er/Snapkg/blob/development/repositories/default/index.json)   | This is the default repository that comes with new installs of Snapkg. Packages that include executable Javascript are not allowed.  |
| **js**           |   repositories/js/index.json   | An alternative to the default repository and allows packages with executable Javascript. |
| **dev**    |  [repositories/development/index.json](https://raw.githubusercontent.com/elfin8er/Snapkg/development/repositories/development/index.json)   | A repository for testing and developing packages for Snapkg. |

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

Below is the schema for a repository's manifest (as of vers 0.2):

```typescript
{
  schema: number;
  name: string;
  version: number;
  url: string;
  packages: {
    schema: number;
    name: string;
    ...
  }[];
}
```

# Packages

A Snapkg package is a collection of (currently just) blocks, and lists that describe them.

## Package structure

Below is the directory structure for a Snapkg package.

```
./SNAPKG
│   manifest.json
│
└───blocks
    └───Snapkg
            blocks.xml
```

* **./SNAPKG**

  - Typically the name of the package

* **./SNAPKG/manifest.json**
  
  - The package's manifest
  - Describes the package

* **./SNAPKG/blocks/Snapkg/blocks.xml**
  
  - The package's blocks
  - This file can be located in a separate location from the manifest.json file.

> **Tip:** This schema allows one to store their blocks.xml in a separate location from the package or repository's manifest.json file.

## Package Schema

Below is the schema for a package's manifest (as of vers 0.2)

```typescript
{
  schema: number;
  name: string;
  version: number;
  issues: string;
  authors: {
    maintainers: {
      name: string;
      contact: string;
      url?: string;
      username?: string;
    }[],
    developers?: {
      name: string;
      contact: string;
      url?: string;
      username?: string;
    }[]
  };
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

* **issues**
  - A link to the package's issue tracker

* **authors**
  - A list of the authors of a package.

* **sources**
  - A list of the sources that the package provides.

# Authors

An author is one who is a main part of the development or maintenance of a package or repository.

Below is an example of an author:

```javascript
{
  "username_github": "elfin8er",
  "username_snap": "elfin8er",
}
```

* **username_github**
  - The author's Github username

* **username_snap**
  - The author's Snap username

A package's authors are split up between developers and maintainers. A package may have any number of each, but must have at least 1 maintainer.

# Sources

A source defines the location of a file to be downloaded and imported into Snap. Currently, this only includes blocks, but it could also possibly be extended to include other assets such as block pallets, scripts, sprites, costumes, audio, etc.

Below is an example of the sources for Snapkg:

```javascript
{
  blocks: [
    {
      "url": "https://raw.githubusercontent.com/elfin8er/Snapkg/master/packages/snapkg/blocks/Snapkg/blocks.xml",
      "provides": [
        {
          "s": "📦Install from %&apos;install_type&apos; %&apos;URL&apos;",
          "type": "command",
          "category": "Snapkg"
        },
        {
          "s": "📦List installed",
          "type": "reporter",
          "category": "Snapkg"
        }
        ...
    }
  ];
};
```
>**Tip:** You can store your blocks in a single .xml file, or you can store each block in its own .xml file.