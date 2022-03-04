## Setting Up a DDS project

To setup a DDS project you'll need to install DDS and add the Trove to DDS's local database. Instructions for this are available on the [[Setup Trove]] Page. 

Once you're setup, you'll need to create a workable project directory that DDS is able to build from. To do this from scratch, head over to the [Official Documentation of DDS](https://dds.pizza/docs/) and follow the tutorial over there to understand the layout of a project. If you want to get started right away. 

I've also created some templates for either a standalone build, a package that can be published to trovepi.dev To use the templates, click the link and click the "Use Template" button in green. Create the new repository on your GitHub and then clone it to your local machine to begin development:

- [DDS Package Template](https://github.com/oraqlle/dds-template)
- [Trove Package Template](https://github.com/oraqlle/trove-template)

Each offers a slightly different setup depending on the type of project you're building. A more concise tutorial for using the templates is available on the [[Templates]] page.

## Verify Clone

To verify a clone worked run the following command in the terminal:

```shell
dds build -t :gcc
```

This should output:

```shell
Hello from the template!
```

## Changing File and Directory Names



**Up Next**
- [[Adding dependencies]]
