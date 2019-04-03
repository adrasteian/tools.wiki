Over the years I have repeatedly needed to create docs and presentation material with representations of folder hierarchies. However I never found any tool that met my requirements so I always ended up manually drawing the result, or screen-shotting a file navigator and manually marking up the result.

tree2dot is a small piece of python that you can point at a folder tree to generate a DOT-format file representing the folder structure. It has an extensive set of options to help automate common tasks (e.g. highlighting certain files, skipping folders, grouping folders etc.).

For example the following command pointed at this repo generates a DOT file ("tools.dot") of the entire folder structure:

`tree2dot.py -t tools -o tools -f gold2`

Next tools.dot can be converted to a .png file using this command:

`dot -Tpng tools.dot -o tools.png`

Here's the resultant graph:
![Tools](http://www.villaadrasteia.com/github/tools.png)
