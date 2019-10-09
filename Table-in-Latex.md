## Latex examples

### Table

Before, add this code in top of the document:

`
\newcommand{\sbar}[1]{{\color{darkgray}\rule{\dimexpr 0.6cm * #1 / 100}{5pt}\color{lightgray}\rule{\dimexpr 0.6cm * (100 - #1) / 100}{5pt}}}  
`

\begin{table}[!t]  
\centering  
\caption{Percentage of projects following recommended practices when maintaining GitHub repositories.}
\label{tab:unmaintained-vs-active-characteristics}  
\begin{tabular}{ l  r  r r l }  
\toprule  
{\bf Maintenance Practice}   & \multicolumn{1}{c}{\bf Active} &  \multicolumn{1}{c}{\bf Unmaintained} & {\bf $d$} & {\bf Effect}	\\  
\midrule  
License                     & \sbar{83} {0.83}  & \sbar{73} {0.73}	& 0.10  & negligible \\  
Home Page                   & \sbar{65} {0.65}  & \sbar{51} {0.51}	& 0.14  & negligible \\  
Continuous Integration      & \sbar{71} {0.71}  & \sbar{45} {0.45}	& 0.26  & small \\  
Contributing Guidelines     & \sbar{44} {0.44}  & \sbar{20} {0.20}	& 0.24  & small \\  
Issue Template              & \sbar{8} {0.08}   & \sbar{2} {0.02}	& 0.06  & negligible \\  
Code of Conduct             & \sbar{13} {0.13}  & \sbar{3} {0.03}	& 0.10  & negligible  \\  
Pull Request Template       & \sbar{3} {0.03}   & \sbar{0} {0.00}       & 0.03  & negligible \\  
Support File                & \sbar{1} {0.01}   & \sbar{1} {0.01} 	& 0.00  & negligible \\  
First-timers-only issues    & \sbar{53} {0.53}  & \sbar{31} {0.31}      & 0.22  & small \\  
\bottomrule  
\end{tabular}  
\end{table}  

[[https://github.com/aserg-ufmg/wiki/blob/master/images/table_example_in_latex.PNG]]