1 download files as this link has show

https://github.com/swenkel/opencv_deb_single_package

from

https://github.com/opencv/opencv_contrib/tree/4.7.0

https://github.com/opencv/opencv/tree/4.7.0

2
unzip these 2 files to build/

copy debian directory to opencv-4.7.0/ as the build-package.sh has show

3

apt install -y doxygen curl

compile in root account:

export DEB_HOST_MULTIARCH=amd64

fakeroot debian/rules binary



