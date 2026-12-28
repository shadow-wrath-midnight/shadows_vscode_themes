GEDIT
Copy the .xml files into the styles folder your gedit uses, then restart gedit
and pick a Shadow scheme in Preferences > Font & Colors.
  Most installs:  ~/.local/share/gtksourceview-4/styles/
  Older gedit:    ~/.local/share/gtksourceview-3.0/styles/
  Newest gedit:   ~/.local/share/libgedit-gtksourceview-300/styles/

JUPYTER (JupyterLab 4.1+ or Notebook 7.1+)
1. Copy ONE .css file to ~/.jupyter/custom/custom.css
2. Start with:  jupyter lab --custom-css
3. Set Settings > Theme to JupyterLab Dark (dark ones) or Light (light ones).
To switch, copy a different file over custom.css and reload the page.
