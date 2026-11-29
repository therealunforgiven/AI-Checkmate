Search Topic: Python scripts to locate edit VIN immobilizer PIN and calculate EEPROM checksums in 95320 24C16 and 93C66 automotive dumps

To change the immo or VIN, you can use the following command:

$ ./95040tool.exe --in Immo\ bin\ with\ SKC\ 05557.bin --immo off --out immoff.bin
Setting Immobiliser: Off
- Immobiliser Off
- Setting backup pages
- Correcting checksums
Writing eeprom bin to: immoff.bin
- Write Successful

$ ./95040tool.exe --in immoff.bin --vin YOURVINGOESHERE00 --out immoffvin.bin
Setting VIN to YOURVINGOESHERE00
- Setting backup pages
- 

To use the Opel Delphi BCM EEPROM Manager, you can follow these steps:

1. Download the latest version of the tool from the GitHub repository.
2. Extract the zipped file to a folder of your choice.
3. Open the folder and locate the "Opel_VIN_PIN_decoder.py" file.
4. Run the Python script using the command: python Opel_VIN_PIN_decoder.py.
5. The tool will prompt you to select the type of EEPROM dump you have (Standard or Byte-swapped).
6. After selecting the appropriate dump type, the tool will display the extracted VIN and PIN codes, along with other vehicle information.
7. You can save the decoded results by exporting them to a professional text report.

Remember to refer to the "README.md" file in the repository for more detailed instructions and information about the tool.
