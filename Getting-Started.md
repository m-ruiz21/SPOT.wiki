# Dependencies:
- Debian-Based Linux distribution is recommended.
- Rust 
- Python 3.11 
- Arduino IDE

# Installation Steps:
For all:
```sh
git clone https://www.github.com/mruiz-21/SPOT.git
cd SPOT
py -3.11 -m venv venv./SPOT.sh -c
```
For linux:
```sh
./SPOT.sh -c
./SPOT.sh -s
./SPOT.sh -i
./SPOT.sh -b
sudo cp ./spot.service /etc/systemd/system
```

For windows:
```
./SPOT --Setup
```
This pulls the git repo, creates the Python virtual environment, activate environment, install Python dependencies, build Rust library, and (for linux only) install SystemD service.

Then, open src/servo_remote/servo_remote.ino in the Arduino IDE, compile it and upload it to the Arduino.  