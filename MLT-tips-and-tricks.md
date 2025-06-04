Welcome to the datatjej.github.io wiki!

## Copy FROM local machine TO mltgpu
* `scp -r -P 62266 diryouwanttocopy guserbto@mltgpu.flov.gu.se:`

## Copy TO local machine FROM mltgpu
* `scp -r -P 62266 guserbto@mltgpu.flov.gu.se:/home/guserbto@GU.GU.SE/diryouwanttocopy .` <-- the dot represents the current directory on your local machine

## Tensor/GPU --> NumPy/CPU and vice versa
- `data = torch.from_numpy(data).cuda()`
- `data = data.cpu().detach().numpy()`

## Jupyter Notebook (If there are any troubles opening it via mltgpu itself)

* Do `ssh -p 62266 guserbto@mltgpu.flov.gu.se`
* Do `jupyter notebook` in the right folder. Notice the port number that's displayed in the URL. 
* Open another terminal window (without logging into mltgpu) and do: <br> 
`ssh -N -f -L localhost:8888:localhost:8888 -p 62266 guserbto@mltgpu.flov.gu.se` where `8888`is the previously displayed port. 

## Vim
* save and quit: `esc` + `:x` 

## Check GPU usage continuously
1. `nvidia-smi -l 1`

## Check which users are running what jobs on the GPU
1. ``ps -up `nvidia-smi -q -x | grep pid | sed -e 's/<pid>//g' -e 's/<\/pid>//g' -e 's/^[[:space:]]*//'` ``

## TMUX commands
* `tmux ls` - list all your active tmux sessions
* `tmux new -s name_of_session` - create a tmux session with a specific name
* `tmux kill-session -t name_of_session` - kill a specific tmux session
* `Ctrl+b and then d` - detach from a session (do `ctrl-b` first, then press `d`) 
* `tmux attach-session -t name_of_session` - reattach to session
- `Ctrl+b and then [` - to be able to scroll through iPython output (e.g. from Jupyter Notebook, in order to see URL+token)
- `Ctrl+c` - to exit scroll/copy mode.  

## Manage virtual environments
* `conda info --envs` - list all virtual environments
* `conda list -n <name_of_env>` - list installed packages
* `source activate <name_of_environment>` - activate an environment 
* `conda remove --name name_of_environment --all` - remove a specific virtual environment

## Download the Flicker30k dataset from Kaggle onto mltgpu

1. Create a [virtual environment](https://datatjej.github.io/Skapa-en-virtuell-milj%C3%B6-f%C3%B6r-Python-med-conda/) for Kaggle on the mltgpu: `conda create -n kaggle_env python=3.7` (this requires you to first install conda)<br>
2. Activate the environment: `conda activate kaggle_env`<br>
3. Install the kaggle package: `python3 -m pip install kaggle` <br>
4. Go to the [Flicker image dataset page](https://www.kaggle.com/hsankesara/flickr-image-dataset) on Kaggle. Click on the three vertical dots next to "New notebook" and then "Copy API command".<br>
5. Go to the folder where you want to download the dataset and copy-past the command.<br>

## Windows Command Prompt (cmd)
* Create empty file: `type nul > filename.txt`
* Create empty directory: `mkdir <directoryname>`
* List files and directories: `dir`