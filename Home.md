Welcome to the modelsim wiki!


http://www.pldworld.com/_hdl/2/_ref/se_html/manual_html/c_proj17.html

Order in which ModelSim searched for ```modelsim.ini```:
1. use $MODELSIM (set to "/<path>/modelsim.ini")
1. use ./modelsim.ini
1. use $(MODEL_TECH)/modelsim.ini;
1. use $(MODEL_TECH)/../modelsim.ini;



```
MODELSIM="./modelsim.ini" vivado -mode tcl
compile_simlib -simulator -directory <path of compiled library results>
```