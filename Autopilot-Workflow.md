# 1. Data Collection (On Raspberry Pi)
> Power up the Raspberry Pi from the GPIO pins is recommended.
```bash
cd ~/BearCart/scripts
python collect_data.py
```
> Data will be saved to `~/BearCart/data/<year-month-day-hour-minute>/` directory automatically. Check if such directory contains an non-empty `image/` directory and a `labels.csv` file.

# 2. Data Transfer (from RPi to host)
> Power up the Raspberry Pi from the USB-C port is recommended.
```bash
rsync -rv ~/BearCart/data/<year-month-day-hour-minute> <username>@<ip_address>:~/BearCart/data/
```
__Example:__
```bash
rsync -rv ~/BearCart/data/2022-02-22-22-22 team-a@192.168.0.112:~/BearCart/data/
```

# 3. Autopilot Model Training (On host machine)
> Power up the Raspberry Pi from the USB-C port is recommended.
## 3.1. Remotely access to the host computer from Raspberry Pi
```bash
ssh <username>@<ip_address>
```
__Example:__
```bash
ssh team-a@192.168.0.112
```
> You'll be asked to confirm the remote access the first time to do so. You'll also need to input password for the account on that host machine. You won't see your password in any format when you type it.

## 3.2. Run model training script
```bash
python ~/BearCart/scripts/train.py <year-month-day-hour-minute>
```
__Example:__
```bash
python ~/BearCart/scripts/train.py 2022-02-22-22-22
```
> A trained autopilot model will be saved as `~/BearCart/data/<year-month-day-hour-minute>/DonkeyNet-0.001lr-15epochs.pth`.

# 4. Model Transfer (from host to RPi)
> Power up the Raspberry Pi from the USB-C port is recommended.

> __Log out from the host machine by pressing `Ctrl+d` in terminal.__
```bash
rsync -rv <username>@<ip_address>:~BearCart/data/<year-month-day-hour-minute>/DonkeyNet-15epochs-0.001lr.pth ~/BearCart/models/ 
```
__Example:__
```bash
rsync -rv team-a@192.168.0.112:~/BearCart/data/2022-02-22-22-22/DonkeyNet-15epochs-0.001lr.pth ~/BearCart/models/ 
```

# Run Autopilot (On Raspberry Pi)
> Power up the Raspberry Pi from the GPIO pins is recommended.
```bash
python ~/BearCart/scripts/autopilot.py
```

