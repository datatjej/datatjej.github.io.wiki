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