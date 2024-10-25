Welcome to the modelsim wiki!


http://www.pldworld.com/_hdl/2/_ref/se_html/manual_html/c_proj17.html

Order in which ModelSim searched for ```modelsim.ini```:
1. use $MODELSIM (set to "/<path>/modelsim.ini")
1. use ./modelsim.ini
1. use $(MODEL_TECH)/modelsim.ini;
1. use $(MODEL_TECH)/../modelsim.ini;



Questa Starter:
- [Download](https://www.intel.com/content/www/us/en/software-kit/826872/questa-intel-fpgas-pro-edition-software-version-24-2.html)
- [License](https://licensing.intel.com)
- Configure:
  - ```LM_LICENSE_FILE="/opt/tools/questa/LR-197422_License.dat"```
  - ```export LM_LICENSE_FILE```
- Path:
  - ```PATH="/opt/tools/questa/questa-24.2.0.40/questa_fse/bin:$PATH"```
  - ```export PATH```