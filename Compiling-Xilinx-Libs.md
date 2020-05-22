```
MODELSIM="./modelsim.ini" vivado -mode tcl
compile_simlib -simulator modelsim \
               -simulator_exec_path {/opt/tools/intelFPGA_lite/16.1/modelsim_ase/bin} \
               -family all \
               -language all \ 
               -library all \
               -dir {/opt/gitrepos/modelsim/examples/altera_libs_example/xilinx_libs} \
               -verbose 
```

```
vivado -mode tcl
set MODELSIM "./modelsim.ini"
compile_simlib -simulator modelsim -simulator_exec_path {/opt/tools/intelFPGA_lite/16.1/modelsim_ase/bin} -family all -language all -library all -dir {/opt/gitrepos/modelsim/examples/altera_libs_example/xilinx_libs} -verbose
```