In order to correctly build for our support matrix, we need to also release binaries for MacOS ARM something which Github Actions does not support out of the box. Our solution is to manually start up 3 EC2 instances for MacOS ARM 11, 12, 13.

There are 4 steps to manually starting up a macos arm runner:
1. Allocating 3 Dedicated Hosts
2. Launching 3 MacOS Instances
3. SSH-ing to those 3 instances and registering them as Github Actions runners
4. Cleanup!

## Step 1: Allocating Dedicated Hosts
Standing up an Mac EC2 instance requires macos hardware. Dedicated hosts are AWS's way of allowing us to reserve backend hardware that we can then use to standup an EC2 instance.

We need 3, one for each EC2 instance.

1. Find "Dedicated Hosts" from the AWS EC2 menu and click "Allocate Host" in the top right.
2. Complete the following information:
 * Name tag: 
 * Instance Family: mac2
 * Instance Type: mac2.metal
 * Host maintenance is auto-enabled but is not supported for mac, so un-check the box
3. Click "Allocate" to allocate the host

## Step 2: Launch Instances

We need 3 instances

1. Click "Launch Instance" from AWS EC2
2. Complete the following information:
* Name:
* Amazon Machine Image (AMI): One of ["macOS Ventura", "macOS Monterey", "macOS BigSur"]
* Architecture: 64-bit (Mac-Arm)
* Instance Type: should auto-populate to "mac2.metal"
* Key Pair: your dev key pair
* Security Group: one that allows you access to the machine
3. Expand "Advanced Details" because we need to tell which Dedicated Host for this machine to launch from:
* Tenancy: Dedicated Host
* Target host by: Host ID
* Tenancy Host ID: Choose one of the IDs from the list, anything with 0/8 is free, otherwise you can copy the instance ID from the "Dedicated Host" menu
4. "Launch Instance"

## Step 3: Register EC2 Instances as Github Action Self-Hosted Runners

REQUIRED: You must be an admin or owner of this repo in order to add a self-hosted runner

Directions for this are here: https://github.com/bastionzero/homebrew-tap/settings/actions/runners/new?arch=arm64&os=osx

The important part is the setup. We use specific labels in order to specify each os:
* `macos-11-arm`
* `macos-12-arm`
* `macos-13-arm`

When you get to the setup step it should look as follows:
```
--------------------------------------------------------------------------------
|        ____ _ _   _   _       _          _        _   _                      |
|       / ___(_) |_| | | |_   _| |__      / \   ___| |_(_) ___  _ __  ___      |
|      | |  _| | __| |_| | | | | '_ \    / _ \ / __| __| |/ _ \| '_ \/ __|     |
|      | |_| | | |_|  _  | |_| | |_) |  / ___ \ (__| |_| | (_) | | | \__ \     |
|       \____|_|\__|_| |_|\__,_|_.__/  /_/   \_\___|\__|_|\___/|_| |_|___/     |
|                                                                              |
|                       Self-hosted runner registration                        |
|                                                                              |
--------------------------------------------------------------------------------

# Authentication


√ Connected to GitHub

# Runner Registration

Enter the name of the runner group to add this runner to: [press Enter for Default] 

Enter the name of runner: [press Enter for ip-172-31-5-155] 

This runner will have the following labels: 'self-hosted', 'macOS', 'ARM64' 
Enter any additional labels (ex. label-1,label-2): [press Enter to skip] macos-13-arm <-------- IMPORTANT

√ Runner successfully added
√ Runner connection is good

# Runner settings

Enter name of work folder: [press Enter for _work] 

√ Settings Saved.
```
## Step 4: Cleanup
Alright, so manual cleanup sucks. 
1. `Terminate` the EC2 instances. This is going to take 10-20 minutes. 
2. Dedicated Hosts MUST be allocated for 24 hours before you can release them, so wait 24 hours and then release those. Don't forget! They're expensive.



