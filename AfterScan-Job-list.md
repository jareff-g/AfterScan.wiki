### How to use the AfterScan job list
<p align="center">
<img src="https://github.com/jareff-g/AfterScan/assets/98735354/68503ba5-d4f8-41a8-8e25-edf7725cb8ff" width="800" />
</p>

The AfterScan job list is simple to use. Each of the four buttons perform the function they are named after:
- Add Job: Creates a job using the current settings in the AfterScan UI and adds it to the list
- Delete Job: Removes a job from the list
- Mark as run/Rerun job: Toggles the 'run/not run' status of the selected job
- Start batch: Runs all the jobs in the list which are still pending (in black)

Current job being run is highlighted in blue. Once completed it will be changed to green. In case of error it will be set in red.

Batch processing can be interrupted at any point by clicking on the Stop batch button (actually same button as 'Start batch', text changed).

In addition to the button actions referred above:
- Double clicking on any job in the list will load the settings of that job in the main UI, allowing changes to the job, or to run it independently of the rest of the batch.
- Delete key deleted the job currently selected
- 'R' key reverts the 'done' status of the job currently selected

Also, using the 'Suspend on' radio buttons,  you have the option to suspend the computer where AfterScan is running either at the end of the batch (all jobs completed) or at the end of the current job (in such case the batch is cancelled so that it will not continue running after resuming the computer from suspend state).