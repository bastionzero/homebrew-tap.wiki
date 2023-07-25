# Troubleshooting
This is not the most robust solution in the world and issues are likely to arise. Here are some common ones with my own observations, although I acknowledge my solutions may be incomplete or wrong. Please feel free to add or edit them.


I have found the test runners to be quite reliable if run on a clean machine. These issues mostly arise when you have to re-run the same workflow on the same machine.


## Dedicated Host status "Pending"
Firstly, macos EC2 instances take 10-20 minutes to shut down. After they're completely gone (aka status is "Terminated") THEN you can shut down the Dedicated Host. 

If you plan on killing one mac EC2 instance to startup another one ON THE SAME Dedicated Host you're going to need to wait 1-2 hours for the host to "clean itself" or whatever. [Grammarly](https://www.grammarly.com/blog/engineering/moving-onpremise-macos-to-aws/) kindly reaffirms this behavior because it sounds nuts.

## fatal: not a git repository (or any of the parent directories): .git
```
==> Fetching bastionzero/homebrew-tap...
fatal: not a git repository (or any of the parent directories): .git
Error: The process '/bin/bash' failed with exit code 128
```

The fix I've found is to uninstall and then reinstall brew. In order to do this, remove the need to type a password when trying to sudo by running
```
sudo visudo
```
and changing the line to: `%admin  ALL=(ALL) NOPASSWD:ALL`
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/uninstall.sh)"
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```