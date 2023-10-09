### How to use the AfterScan job list
<p align="center">
<img src="https://user-images.githubusercontent.com/98735354/204084024-5fb9bc34-0ef8-4b27-8e9d-284f25544e15.png" width="800" />
</p>

The AfterScan job list is simple to use. Each of the four buttons perform the function they are named after:
- Add Job: Creates a job using the current settings in the AfterScan UI and adds it to the list
- Delete Job: Removes a job from the list
- Rerun Job: Sets an already executed job (highlighted in greed) to be rerun in the next batch
- Start batch: Runs all the jobs in the list which are still pending (in black)

Current job being run is highlighted in blue. Once completed it will be changed to green. In case of error it will be set in red.

Batch processing can be interrupted at any point by clicking on the Stop batch button (actually same button as 'Start batch', text changed).

In addition to the button actions referred above:
- Double clicking on any job in the list will load the settings of that job in the main UI, allowing changes to the job, or to run it independently of the rest of the batch.
- Delete key deleted the job currently selected
- 'R' key reverts the 'done' status of the job currently selected
