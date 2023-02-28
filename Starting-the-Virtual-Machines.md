After [[installing Tartelet|Installing Tartelet]], [adding your GitHub Credentials](https://github.com/shapehq/tartelet/wiki/Configuring-Tartelet#adding-the-github-credentials), and [creating your first virtual machine](https://github.com/shapehq/tartelet/wiki/Configuring-Tartelet#creating-a-virtual-machine), you are now ready to start running the fleet of virtual machines.

First off, make sure you understand what _a fleet of virtual machines_ mean by referring to the [Terminology table](https://github.com/shapehq/tartelet/wiki#%EF%B8%8F-terminology). Essentially, the fleet of virtual machines are the virtual machines running the GitHub Actions runners.

## Starting the Fleet of Virtual Machines

Once Tartelet is installed and configured, you can select Tartelet's menu bar item to start the virtual machines as shown in the screenshow below.

<div align="center">
<img src="https://github.com/shapehq/tartelet/blob/main/wiki/starting-the-virtual-machines/menu-bar-start.png?raw=true" alt="Tartelet's menu bar item with the Start option highlighted" width="300" />
</div>

Selecting Start will launch one or two virtual machines, depending on the number of virtual machines you have configured Tartelet to run in the settings. Each virtual machine will register itself as a runner on your GitHub organization.

Once the virtual machines are booted and the runner has started, you should see them under your GitHub's organization settings as shown on the screenshot below.

<div align="center">
<img src="https://github.com/shapehq/tartelet/blob/main/wiki/starting-the-virtual-machines/github-runners-list.png?raw=true" alt="Organization settings listed two self-hosted GitHub runners" width="700" />
</div>

## Stopping the Fleet of Virtual Machines

Select Tartelet's menu bar item followed by Stop to shutdown all virtual machines. Note that this will cancel any jobs that are in progress.

<div align="center">
<img src="https://github.com/shapehq/tartelet/blob/main/wiki/starting-the-virtual-machines/menu-bar-stop.png?raw=true" alt="Tartelet's menu bar item with the Stop option highlighted" width="300" />
</div>