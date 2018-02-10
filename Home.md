Welcome to the image-tracking wiki!
# prerequisite
to use camera ZED we need to install cuda and nvidia driver
here, cuda=9.1 nvidia=390 opencv=3.1 sdk=2.3
## installation
* nvidia driver : http://www.linuxandubuntu.com/home/how-to-install-latest-nvidia-drivers-in-linux
* cuda : just get run file 
* after installation of cuda in bashrc
```
export PATH=/usr/local/cuda-9.1/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-9.1/lib64\{LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
# ZED SDK & opencv installation 

* https://docs.stereolabs.com/overview/getting-started/installation/
# ZED camera check 
    cd /usr/local/zed/tools/
    ./ZED Diagnostics
# ZED ros wrapper 
compressed image transport - JPEG ~~ error : 
zed_camera launch file - openni mode =1  

# caffe installation 
* hdf5 error: modify Makefile.config as below 
```
+INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/
+LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu/hdf5/serial/
```
