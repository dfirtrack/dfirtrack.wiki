# Playing around with example data

_The following explanations only apply for **develop** branch at the moment._

To test some importing features (known as "Importers" or "Creators") of DFIRTrack, some files containing example data are delivered.
These files should help you to understand, how some features work.
They should also show you, how formats of files are expected to be (note that there is no complete test for proper format or content in every case at the moment).

## Systems creator

### What it is good for

This _creator_ creates a bunch of systems with same subset of properties (but of course different hostnames / system names).
It is useful for creating a lot of similar systems without the need of generating them by hand.

### How to use it

This applies to the module `dfirtrack_main.creator.systems_creator.systems_creator`.
Therefore the corresponding file is also named `dfirtrack_main.creator.systems_creator.systems_creator`.

You can find the creator in the systems list page at the button "Creator".
Copy the content of the file (strictly speaking just a list of system names) to the text field.
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be created.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.
