# Modules

Great Lakes uses a system called LMod (https://lmod.readthedocs.io/en/latest/) to easily load and unload software. 

You can run the following command to determine whether a program you want is available:

`module spider <program_name>`

For example, try locating the RNA alignment package STAR (https://github.com/alexdobin/STAR):

`module spider STAR`

To load a module, use the following command:

`module load Bioinformatics`

To list loaded modules, use the following command:

`module list`

To clear all modules, use the following command:

`module purge`

I have also placed some custom modules in Baucom lab long-term storage: /nfs/turbo/rsbaucom/lab/Lmod

To use them, first type: 

`module use /nfs/turbo/rsbaucom/lab/Lmod`

Then,

`module load [module_name]`

In some cases, the Baucom Lab module is a newer version of the Great Lakes module. You can choose which to use.

## Commonly used modules and their locations

### Great Lakes built-in modules

 Bioinformatics

 Bioinformatics  gcc/10.3.0-k2osx5y

### Baucom custom modules

 bcftools_module

 gffread_module

 orthofinder_module

 SRA_tools_module

 STAR_module
