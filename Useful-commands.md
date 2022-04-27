* `source ~/.bashrc` to load bash profile


* `mkvirtualenv [environment_name]` Create a Python virtual environment
* `lsvirtualenv` List virtual environments installed on your system
* `rmvirtualenv` Remove a virtual environment
* `workon` Activate a Python virtual environment
* `deactivate` Exits the virtual environment taking you back to your system environment

Our virtual environment:
* `workon v_env3.6`

Use this instead of pip to avoid version conflicts
* `python3.6 -m pip install`

Use this to capture an image
* `take-photo` which uses `nvgstcapture-1.0 --automate --orientation=180 --capture-auto`

Use this for Jetson Nano live-streaming through flask:
* Run `python3 /home/plantdoctor/project/web_streaming.py` on Jetson Nano, then on your web-browser, go to the Ip address with the port number included
* If the camera stops working, run `sudo service nvargus-daemon restart` to reset the nvargus-daemon