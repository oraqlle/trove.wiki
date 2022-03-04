# Setting Up a DDS project

To setup a DDS project you'll need to install DDS and add the Trove to DDS's local database. Instructions for this are available on the [[Setup Trove]] Page. 

Once you're setup, you'll need to create a workable project directory that DDS is able to build from. To do this from scratch, head over to the [Official Documentation of DDS](https://dds.pizza/docs/) and follow the tutorial over there to understand the layout of a project. If you want to get started right away. 

I've also created some templates for either a standalone build, a package that can be published to trovepi.dev To use the templates, click the link and click the "Use Template" button in green. Create the new repository on your GitHub and then clone it to your local machine to begin development:

- [DDS Package Template](https://github.com/oraqlle/dds-template)
- [Trove Package Template](https://github.com/oraqlle/trove-template)

Each offers a slightly different setup depending on the type of project you're building. A more concise tutorial for using the templates is available on the [[Templates]] page.

---

## Configuration

Once you've cloned the repository, you'll need to make some changes to the projects package.json5 and library.json5 files. You'll see a directory layout like this:

```plain
<root>/
├── src/
│   ├── template-library-directory/
│   │   ├── template-header.hpp
│   │   └── template-header.test.cpp
│   ├── template-src.test.cpp
│   └── template-src.main.cpp
├── .gitignore
├── CONTRIBUTING.md
├── library.json5
├── LICENSE
├── package.json5
└── README.md
```

**Note:** For information on the usage of `.main.cpp` and `.test.cpp` file extension convention, checkout the [DDS Documentation](https://dds.pizza/docs/guide/packages.html) on its design and usage.
You change the names of the `template-src` and `template-header` files for both the test and main versions to any desired name. You'll also have to update the included files if/when you change the names of the files.
