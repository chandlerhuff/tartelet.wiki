> [!CAUTION]
> Pre- and post-run scripts are not supported as of version 0.8.0 of Tartelet.
> 
> Due to changes introduced in 0.8.0, the support for pre- and post-run scripts has to be revisited. As we are not currently using these scripts at Shape, it has not been a priority to support them. If there is demand for the pre- and post-run scripts then we are happy to consider ways that they can be supported in a future version of Tartelet.

***

Tartelet can be configured to run a pre- and post-run script for every job that the GitHub Actions runner in a virtual machine executes.

The pre- and post-run scripts are run by the GitHub Actions runner but in order for the runner to pick up the scripts, they must be transferred from your host machine to the the virtual machines each time the virtual machine is created. Follow the steps below to add a pre- or post-run script to the virtual machines.

#### 1. Stop the virtual machines

The first thing you should do is to ensure that the virtual machines are not running by selecting Tartelet's menu bar item and then selecting "Stop".

<div align="center">
<a href="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/stop-virtual-machines.png?raw=true"><img src="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/stop-virtual-machines.png?raw=true" alt="Screenshot of the menu presented by selecting Tartelet's menu bar item with the Stop menu item highlighted." width="350" /></a>
</div>

#### 2. Open the resources folder

Select Tartelet's menu bar item again and then select "Open Resources". This will open a Finder window that containing one or two files. These files are not important right now.

The folder is located at `~/Library/Application Support/dk.shape.Tartelet/Virtual Machine Resources` but may not exist if you have not run the virtual machines yet. Opening the folder through the "Open Resources" menu bar item ensures that it exists.

<div align="center">
<a href="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/open-resources.png?raw=true"><img src="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/open-resources.png?raw=true" alt="Screenshot of the menu presented by selecting Tartelet's menu bar item with the Open Resources menu item highlighted." width="350" /></a> <a href="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/resources-without-scripts.png?raw=true"><img src="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/resources-without-scripts.png?raw=true" alt="Screenshot of the Finder window presented after selecting Open Resources." width="350" /></a>
</div>

#### 3. Create your pre- and/or post-run scripts in the folder

Finally, create to your pre- and/or post-run run scripts in the folder. It is key that your scripts are named as Tartelet expects. See the table below for the expected names.

|Phase|Filename|
|-|-|
|Pre-run|`pre-run.sh`|
|Post-run|`post-run.sh`|

For the sake of this example, we will create the two following two scripts.

**pre-run.sh**
```bash
#!/bin/bash
echo "🚀 The job is about to start."
```

**post-run.sh**
```bash
#!/bin/bash
echo "🏁 The job has ended."
```

<div align="center">
<a href="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/resources-with-scripts.png?raw=true"><img src="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/resources-with-scripts.png?raw=true" alt="Screenshot of the folder containing the two scripts." width="450" /></a>
</div>

#### 4. Test that it works

You can now start the virtual machines again and verify that your pre- and/or post-run scripts work by starting a GitHub Actions job on your runners. You can see the output of the scripts in the "Set up runner" and "Complete runner" phases in the workflow's log on github.com

<div align="center">
<a href="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/example-run.png?raw=true"><img src="https://github.com/shapehq/tartelet/blob/main/wiki/adding-pre-and-post-run-scripts/example-run.png?raw=true" alt="Screenshot of a workflow's run showing the messages echoed by our pre-run.sh and post-run.sh example scripts that were created earlier." width="450" /></a>
</div>