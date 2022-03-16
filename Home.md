# Documentation Tool
## Sphinx will be the documentation tool for our project.
### Sphinx's usage:
> Sphinx is a process which makes creating intelligent and attractive documentation simple.

> Sphinx is a documentation generator or tool that automatically generates cross-references, indices, and other metadata from a set of plain text source files.

> One of Sphinx's key goals is to make it simple to document objects (in a broad sense) in any domain.

## Sphinx has some  distinct features:

> **Structure of hierarchy:** A document tree can be easily defined, with automatic links to siblings, parents, and children.

> **Handling of code:** Pygments highlighter for automated highlighting

> **Indexes created automatically:** There are both universal and language-specific module indices.

> **Formats for output:** ePub, Texinfo, instructional pages, plain text, HTML (including Windows HTML Help), LaTeX (for printable PDF versions), ePub, Texinfo, plain text.

## Sphinx's drawbacks:

> The only disadvantage is that it takes some configuration (using Makefiles), and the documentation for getting started assumes that the user is starting from scratch.

> It can also be executed with a quickstart script that uses default settings, but this still necessitates numerous steps.

>  Works with Python 2 and 3 and dynamically loads docstrings via introspection.

## How to Begin:

Sphinx is primarily used for documentation, particularly handwritten documentation, but it may also be used to create blogs, homepages, and even books. The richness of Sphinx's default plain-text markup format, reStructuredText, as well as its extensive expansion features, account for much of its power.

The purpose of this document is to provide you a quick overview of Sphinx and how it can be used. After you've finished here, you can move on to the installation tutorial and an introduction to Sphinx's default markup format, reStucturedText.

### Putting the documentation sources together:

The source directory is the root path of a Sphinx library of plain-text document sources. This directory also includes the conf.py Sphinx configuration file, which allows you to customize how Sphinx analyzes your sources and generates your documentation.

Sphinx includes a script called sphinx-quickstart that produces a source directory and a default conf.py file with the most helpful configuration parameters based on a few questions you answer.

Run $ sphinx-quickstart to get started.

### How to set up Sphinx?

On Windows, open Command Prompt and type the command below.

### pip install -U sphinx
Please be advised of this. [The Setup Procedure](https://www.youtube.com/watch?v=b4iFyrLQQh4&t=186s&ab_channel=avcourt)

## Sphinx commenting style:

### For class:
````
```
This class is made up of...........
The functionality of this class is.......
```
````

### For method:

````
```
This method is used to connect to database......

:param name: ...... - param functionality
:param type: .....
:return: ........
```
````

Example:
```
"""
DatabaseSetingsModule
----------------------
This is a Module which has Class for Database and database Settings

"""


class Database(object):

    """Database Class which is responsile for connecting to databse """

    def __init__(self, connection_string):
        """
        This is connection string o connect to sql server
        :param connection_string: str
        """
        self.connection_string = connection_string

    def connect(self) -> True:
        """
        This method is used to connect to database
        :return: Bool
        """
        print("connected to database")
        return True

```
### An example of source code documentation is as follows:

![image](https://user-images.githubusercontent.com/98202936/158649716-cda4417a-c461-4149-8bbc-2d5e493eba65.png)

### HTML Documentation

![image](https://user-images.githubusercontent.com/98202936/158650046-fae74a72-3c47-42d3-bd6c-172fcbfc3556.png)


## If you want to learn more, go visit:

If you want to know more about sphinx: [Official Documentation](https://www.sphinx-doc.org/en/master/)

### Reference:

Official Sphinx Website [Sphinx](https://www.sphinx-doc.org/en/master/)


