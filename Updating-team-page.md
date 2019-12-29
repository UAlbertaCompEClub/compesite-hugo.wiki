The information for each member is kept in a separate markdown file under _content/team/sr-execs/_ and _content/team/jr-execs/_. Each markdown file corresponds to a [member fragment](https://themes.gohugo.io//theme/syna/fragments/member/#members) in the Syna theme. However, editing these markdown files by hand is kind of a pain since the front matter variable _weight_ controls the ordering of each exec. So, a script is provided to do this for us.

### Add dependencies for the script
Run from root of the repo:

`pip install -r content/scripts/requirements.txt`

Note: you may want to do this in a [virtual environment](https://docs.python.org/3/tutorial/venv.html) so you don't pollute your system python packages. But this is not required.

### Update execs.json

The information for all senior execs is located _content/team/sr-execs/execs.json_ and the information for junior execs in _content/team/jr-execs/execs.json_. The schema for these files are the same. 

Contents of an _content/team/sr-execs/execs.json_:
```jsonc
[
    {
        "name": "Navras Kamal",
        "position": "Co-President",
        "image": "execs/navras-kamal.jpg"
    },
    {
        "name": "Alex Chen",
        "position": "Co-President",
        "image": "execs/alex-chen.jpg"
    },
    // and so on
]
```

Update the _execs.json_ file. Note: the path to the image is relative to _static/images_.

### Generate markdown files using script

Then, run the script from the root of the repo to generate markdown files from this json file:

`python scripts/generate-member-pages.py content/team/sr-execs/`

Note: you may have to rerun the hugo server to properly render these changes to the site. 

To update the junior execs, replace _sr-execs_ with _jr-execs_ in the above commands.