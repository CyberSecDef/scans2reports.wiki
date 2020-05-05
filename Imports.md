# Possible Imports
The Scans To Reports generator is able to import many of the DoD mandated scan file types in order to generate the aggregated report package.  These imports include:
* .ckl - STIG/Checklist files
* .nessus - ACAS Scan Results
* .xml - SCAP Scan Files (XCCDF)
* .csv - Mitigation Statement Answer Files
* .xlsx/xlsm - Old POAM's for mitigation statements, eMASS Test Result Exports for Control Mapping.

_It should be noted that none of the above-mentioned files are 'required' for the application to run.  For example, the application will generate the applicable reports if only CKL files are submitted.  The Excel and CSV enhancements will just not be executed.  The same goes for submitting just ACAS .nessus files.  This ensures the tool is capable of working with the RMF package scans at any state in the package generation process._
