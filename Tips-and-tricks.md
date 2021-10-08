Welcome to the datatjej.github.io wiki!

## LaTeX cheat sheet
* For *cursive text*: `\textit{}`
* For *emphasized text*: `\emph{}`
* For **bold text**: `\textbf{}`
* For `code` font: `\texttt{}`
* For fancy small caps: `\textsc{}`
* For mathematical formulas: `\[`...`\]`
* For url: `\url{http://acl2020.org/downloads/acl2020-templates.zip}`
* For quote (with indentation on both sides): `\begin{quote} ... \end{quote}`
* For (Gusfield 1997) reference: `\citep{Gusfield:97}`
* For "Gusfield (1997) showed that..." reference: "`\citet{Gusfield:97}` showed that..."
* For paragraph: `\paragraph{text goes here}`
* Escape Latex-specific characters (e.g. %) with backslash: `\%`
* Link to appendix: "Refer to Appendices`~\ref{sec:appendix}` and `\ref{sec:supplemental}` for further information." <br>
NB: this assumes that the "Appendices" section has a label:<br> 

   `\section{Appendices}`<br>
   `\label{sec:appendix}`<br>

* For inserting an image, create an image folder with the image and then add the following to your text document:

    `\usepackage{graphicx}`#put this at the top of the document with the other packages <br>
    `\usepackage{float}`   #put this at the top of the document with the other packages <br><br>
 
    `\begin{figure}[H]` <br>
    `\centering` <br>
    `\includegraphics[width=7cm]{images/tree.jpg}` <br>
    `\caption{my tree}` <br>
    `\label{fig:mytree}` <br>
    `\end{figure}` <br>

* Double click on image or other element in the Latex compiler window to get to the relevant section in the code.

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
* Open another terminal window (without logging into mltgpu) and do: `ssh -N -f -L localhost:8949:localhost:8949 -p 62266 guserbto@mltgpu.flov.gu.se` where `8949`is the previously displayed port. 

## Vim
* save and quit: `esc` + `:x` 

## Ubuntu terminal shortcuts
* Check size of directories: `du -h --max-depth=1`
* Empty the trash:
1. `cd .local/share/Trash/files`
2. `rm -rf *`  
* Use `grep -R "some_string" *` to find all files in a directory containing some string.
* Use forward slash `/`to **search for a string** after opening a file with vim (`vi`).
* Check Linux distribution: `hostnamectl`
* Check Ubuntu version of Windows Subsystem for Linux: `lsb_release -d`
* List hidden files with the -a flag: `ls -a` 

## Check GPU usage continuously
1. `nvidia-smi -l 1`

## Check which users are running what jobs on the GPU
1. ``ps -up `nvidia-smi -q -x | grep pid | sed -e 's/<pid>//g' -e 's/<\/pid>//g' -e 's/^[[:space:]]*//'` ``

## TMUX commands
* `tmux ls` - list all your active tmux sessions
* `tmux new -s name_of_session` - create a tmux session with a specific name
* `tmux kill-session -t name_of_session` - kill a specific tmux session
* `Ctrl-b + d` - detach from a session (do `ctrl-b` first, then press `d`) 
* `tmux attach-session -t name_of_session` - reattach to session

## Manage virtual environments
* `conda info --envs` - list all virtual environments
* `conda remove --name name_of_environment --all` - remove a specific virtual environment

## Download the Flicker30k dataset from Kaggle onto mltgpu

1. Create a [virtual environment](https://datatjej.github.io/Skapa-en-virtuell-milj%C3%B6-f%C3%B6r-Python-med-conda/) for Kaggle on the mltgpu: `conda create -n kaggle_env python=3.7` (this requires you to first install conda)<br>
2. Activate the environment: `conda activate kaggle_env`<br>
3. Install the kaggle package: `python3 -m pip install kaggle` <br>
4. Go to the [Flicker image dataset page](https://www.kaggle.com/hsankesara/flickr-image-dataset) on Kaggle. Click on the three vertical dots next to "New notebook" and then "Copy API command".<br>
5. Go to the folder where you want to download the dataset and copy-past the command.<br>
