# Setting Up a Host Machine

The following document describes in detail how we are configuring our host machines at [Shape](https://shape.dk).

These details are provided as guidance both for ourselves so we can remember how to replicate ourselves and for people who want to be taken through the entire process of configuring a host machine.
That said, these steps are not stricly needed for configuring Tartelet as your setup may vary.

## Renting a Machine

We rent our machines from [MacStadium](https://www.macstadium.com).

[🏞️ See an example configuration in this screenshot.](https://github.com/shapehq/tartelet/blob/main/wiki/selecting-a-machine.png?raw=true)

#### 1. Choose the location

The location of the machine does not matter much but out of the options offered by MacStadium, we have the lowest latency from Copenhagen to Dublin. However, it may be that your preferred machine is not available in Dublin. In this case Atlanta is the next best choice.

#### 2. Choose the hardware

Make sure to choose a machine with an Apple Silicon chip.

> **Note**
> 
> We have found the M2 machines to be up to 30% slower than the machines with an M1 chip.
> This decrease in performance is likely due to the slower read/write speed of the SSD in the M2 machines.

#### 3. Choose a version of macOS

When renting a machine, make sure to choose a machine with an Apple Silicon chip and have the latest version of macOS pre-installed on the machine.

#### 4. Rename the machine

Make sure to rename the machine so it is distinguishable from other machines. We name our machines after characters in the [Frozen Disney movie](https://disney.fandom.com/wiki/Frozen#Cast).

[🏞️ See an example in this screenshot.](https://github.com/shapehq/tartelet/blob/main/wiki/renaming-the-machine.png?raw=true)

#### 5. Take note of the credentials

You should have received an e-mail with the details of the new machine, including it's static IP address and the username and password used to connect to the machine in the following steps.

We store these credentials in a vault in 1Password. It is **important** that the password of the administrator account on the new machine is changed. We will do this later in this guide.

> **💡 Tip**
> 
> Add the IP address to your /etc/hosts file with the name chosen in step 4 to avoid remembering the IP address and using the name of the machine when connecting to it going forward.
>
> ```
> 127.0.0.1        localhost
> 123.456.123.456  olaf
> ```

## Configuring the Machine

The following section describes the nitty gritty details of configuring the machine. We follow these steps closely so all of our machines are configured in the same way.

#### 1. Connect to the Machine using the administrator account

Use Finder to connect to the machine using VNC. Open Finder and select Go -> Connect to Server (⌘K) in the menu bar. Enter `vnc://administartor@{YOUR IP ADDRESS}` in the address field. You will be asked to enter the password of the administrator account.

You should now se the screen of the rented machine and it will ask you to login using the administrator account. Enter the password to login.

#### 2. Change the password of the administrator account

It is important to change the password of the administrator account as you have just received it in plain text in an e-mail. Do this through the Users & Groups pane in the System Settings app.

#### 3. Create a new account named "runner"

Create an account named "runner" through the Users & Groups pane in System Settings. It is important that this is a standard account, that is, it should not be an administrator. We will use this account to run the Tartelet application. 

The point of the runner account is to avoid using the administrator account as much as possible.

The account details are listed below.

|Field|Value
|-|-|
|New Account|`Standard`|
|Full Name|`runner`|
|Account Name|`runner`|
|Password|Create a secure password using 1Password and make sure the credentials are stored in 1Password.|
|Verify|Re-enter the password
|Password Hint|Leave blank|

#### 4. Change the avatars

Change the avatars of both the administrator and the runner accounts.

We use the panda emoji on a purple background for the administrator account and the robot emoji on a blue background for the runner account. The avatars can be created using the standard emojis and colors in the avatar customizer.

[🏞️ See the avatars in this image.](https://github.com/shapehq/tartelet/blob/main/wiki/select-account-avatars.png?raw=true)