Welcome to the laili wiki!

1 create a setup.py for pyproject.toml

I use tongyiqianwen AI to generate a setup.py 

2 generate a debian directory using stdeb

3 change debian/rule file

I learn from jsonschema which also has no setup.py and only have pyproject.toml (or have poetry)

https://salsa.debian.org/openstack-team/third-party/python-jsonschema/-/tree/debian/dalmatian/debian?ref_type=heads

4 package source code to orig.tar.gz

5 package deb using

dpkg-buildpackage -us -uc