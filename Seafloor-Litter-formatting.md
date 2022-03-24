To start the seafloor formatting it is necessary to choose the kind of marine litter data to be managed.

<img alt="Selection of Seafloor Litter format" src="https://user-images.githubusercontent.com/8235122/159895326-3b477371-4dda-4292-8453-766a1114a3c7.png" width=50%>

Guidelines for EMODnet seafloor data formatting are available at: https://doi.org/10.6092/15c0d34c-a01a-4091-91ac-7c4f561ab508

## The example with Medits files
Here below, a step by step description of a practical example of data format transformation starting from Medits files is provided:

1. The user has to select the litter input file and where the information is located in the provided file (e.g. sheet1, sheet2,...). In the example provided we are formatting a Medits seafloor litter file. 
The 2 original separated files of the Medits format (survey and litter file) have been joined in a single xls file with 2 tabs and this has to be specified to the MLM.
2. The xls input file has to be specified using the dedicated button "Load Litter Input file".
3. It is possible to load a pre-saved Model file that will be used to map the input file. It can be specified using the dedicated "Load Model" button.
4. The user has to define the separator for the output file ('tab' for the EMODnet format). The chosen separator will be used to create the output file.

<img alt="Selection of tabs to use in the input file, input file loading, model loading and field separator choice" src="https://user-images.githubusercontent.com/8235122/159897540-9d6c02cd-9701-44bb-a1d9-793e8db61dda.png" width=50%>

## Model file
If you don’t have a pre-saved Model for the kind of file that you are formatting you can create and save a Model that fits the input file that you want to manage.

By changing the number and the letter that identifies the correct cell in your input file you can create and then save a dedicated Model file.

<img alt="File mapping" src="https://user-images.githubusercontent.com/8235122/159898195-4ff348dc-4a8e-4b67-8e48-7f81d63ada3b.png" width=50%>

<img alt="Saving Model file" src="https://user-images.githubusercontent.com/8235122/159898288-03bd5fc8-e8b5-4e83-b898-28f9a0acc0c8.png" width=50%>


Once the input and model files are correctly and successfully loaded/created, it is possible to check the correctness of the model mapping using the 'Survey' and 'Litter' tabs.

If the input file is correctly mapped pressing the 'Check' button the correct/desired value should appear for the selected field below the 'Check' boxes.

<img alt="Check of the correctness of the model/mapping file" src="https://user-images.githubusercontent.com/8235122/159898647-c11a689d-2dd2-45b3-8118-ad3e2275f3de.png" width=50%>

## Output file
When all the previous tasks are completed:
1. Input file generation/loading
2. Creation/loading of the Model file
3. Check of the correctness of the mapping of Model

then the user can generate the output file to validate it and check the correctness of the result.
The user has to select the field separator desired for the output file. Please remember that the EMODnet seafloor trawlings litter official format foresees the use of "tab" separator.
When generating the output file, a list of logs should be displayed in the shell used to launch the MLM tool. These logs can be useful if something goes wrong during the output generation.

<img alt="Creating the output file" src="https://user-images.githubusercontent.com/8235122/159899156-0bb3b291-0cf6-4b78-a55e-e3c972fdbb6c.png" width=50%>

## Useful formatting tips 
Libreoffice or Excel provides useful functions for the input file formatting here available with some small precautions and suggestions that can streamline the formatting.

* As in Medits format often date fields can be splitted in different fields and the Concat function is very useful create a single date field (e.g. date or timestamp fields; https://help.libreoffice.org/latest/en-US/text/scalc/01/func_concat.html)
* in Medits format coordinates need to be extracted from a single field and then converted in the EMODnet format some libreoffice functions can be useful in this task (e.g. shoot and haul coordinates; https://help.libreoffice.org/latest/en-US/text/sbasic/shared/03120306.html)
* copying and pasting the results of a formula as pure text or number can avoid reading errors or difficulties for MLM and facilitate the creation of the output file (e.g. coordinate conversions)

## Validation
After the formatting process data are ready to be checked with the online validator service provided in the EMODnet Chemistry web site:
https://www.emodnet-chemistry.eu/marinelitter/bottomvalidator

<img alt="Online validation web page" src="https://user-images.githubusercontent.com/8235122/159899507-b7628313-c9ca-478f-9558-35aa2d89dd92.png" width=50%>
