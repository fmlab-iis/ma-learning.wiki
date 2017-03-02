
# Multiplicity Automata Learning Library (MALL)

We apply a probably approximately correct learning algorithm for multiplicity automata to generate quantitative models of system behaviors with a statistical guarantee. Using the generated model, we give two analysis algorithms to estimate the minimum and average values of system behaviors. We show how to apply the learning algorithm even when the alphabet is not fixed. The experimental result is encouraging; the estimation made by our approach is almost as precise as the exact reference answer obtained by a brute-force enumeration.

For more detail information, please see our thesis "[Quantitative Analysis using Multiplicity Automata Learning](http://docdro.id/Mv8YkmH)."

1. <a href="#Download">Where to Download?</a>
1. <a href="#Install">How to Install?</a>
1. <a href="#Use">How to Use?</a>
1. <a href="#Experiment">How to Run the Experiment Results?</a>

<a name="Download" />
## Where to Download?

MALL consists of the following 3 folders:

| Folder        | Description           |
| ------------- |---------------------|
| Src/main           | The core library code in Matlab |
| Src/experiment     | The experiment results presented in the thesis.  |
| Src/enumeration |  The code to generate the enumeration results. |

You can download the latest version of BULL from git:

git clone https://github.com/fmlab-iis/ma-learning.git

<a name="Install" />
## How to Install?

#### Prerequisites
1. Installed Matlab 2016a with [Symbolic Math Toolbox](https://www.mathworks.com/help/symbolic/index.html).
2. Perl 5.24.1

#### Installation
The codes on git are ready to use. You can simply add the path of the directory in the Matlab command window.

<a name="Use" />
## How to Use?

#### Prerequisites

#### Experiment

Open the Matlab

1. For the result of Table1, type the following command in Matlab command line: 
```java
cd('/home/wenchi/Desktop/Artifact Evaluation/Table1') 
experiment
```

2. For the result of Table2, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table2') 
experiment

3. For the result of Table3, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table3') 
experiment

4. For the result of Table4, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table4') 
experiment

5. For the result of Table5, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table5') 
experiment

6. For the result of Table6, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table6') 
experiment

7. For the result of Table7, type the following command in Matlab command line: 
cd('/home/wenchi/Desktop/Artifact Evaluation/Table7') 
experiment

#### Enumeration

1. For the result of enumeration of Table 5, type the following command in Matlab command line: cd('/home/wenchi/Desktop/Artifact Evaluation/Table5') 
os_oracle

2. For the result of enumeration of Table 6, type the following command in Matlab command line: cd('/home/wenchi/Desktop/Artifact Evaluation/Table6') 
mc_oracle

3. For the result of enumeration of Table 7, type the following command in Matlab command line: cd('/home/wenchi/Desktop/Artifact Evaluation/Table7') 
web_oracle

<a name="Use" />
## How to Use?



