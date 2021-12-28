While these Raspberry Pi models may sometimes be able to ostensibly run the Minecraft server, they don't have enough memory to really support one. Your mileage with running a server may vary, and it might run quite slow. But if you wish to try it out anyhow, there are two solutions to this problem.

## Fast solution: Adjusting memory allocations

Minecraft servers generally require 512 megs of memory at a minimum in order to run, but you can try it with less. If it's just you and a friend on the server, this might even work. You can edit the `-Xmx` and `-Xms` arguments in any of the run.sh files to change how much memory is allocated to the Minecraft server on launch. Assuming you're in the `paper-pi` directory, here's how you can create a launcher, which allocates 256MB of memory.

1. Copy `run_512MB_RAM.sh`.
2. Edit the `-Xmx512M` and `-Xms512M` arguments on line 2 to `-Xmx256M` and `-Xms256M`.
3. Give the new file execute permission.

```
cp run_512MB_RAM.sh run_256MB_RAM.sh
nano run_256MB_RAM.sh
chmod +x run_256MB_RAM.sh
```

This solution is not capable of sustaining more than a couple of players at a time.

The script itself should not require extra tweaking besides this to run on a low-memory configuration. I've not personally tested this though, so if the server loads, be careful to backup your world often so you won't lose progress in the event of a server crash.

## Stable solution: Running off a swap file

You can also choose to run off a swap file. This is basically pretending a part of your SD-card is RAM, and using it as such. RAM is good for a lot of random I/O reads and writes, however, flash cards and Raspberry Pis in general are not great at this. As a result, this will probably be quite slow, and if you want to use this, I recommend having an A1 or A2 rated microSD card as bootdisk.

I would recommend you keep memory allocation at a minimum (512MB for 1-5 players, 1GB for anything above) in order to force the Minecraft server to flush memory often and be conservative with memory activity. You can find lots of guides on the internet for how to increase the swapfile, and here is an example of how you would create a 512MB swapfile.

1. Disable the active swapfile.
2. Edit the swapfile configuration. Change the line beginning with `CONF_SWAPSIZE` to `CONF_SWAPSIZE=512`.
3. Initialize the new swapfile configuration and re-enable the swapfile.
4. Reboot.

```
sudo dphys-swapfile swapoff
sudo nano /etc/dphys-swapfile
sudo dphys-swapfile setup && sudo dphys-swapfile swapon
sudo reboot
```

That should be it. You should now be able to run the `run_512MB_RAM.sh` file without running into any issues.