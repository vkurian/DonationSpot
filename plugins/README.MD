# Plugins
 This folder contains all the plugins that will be used 
 - PreventShiftOverbooking:  pre-validation plugin
     -  runs when a Shift Signup record is created
 
 - UpdateDonorTotals: Runs after a donation is created, updated or deleted, and recalculates the donor's lifetime giving and tier
     - ds_donation:  Table that UpdateDonorTotals Plugin watches
   


 ## Not Plugin but important 

- InvalidPluginExecutionException("This shift is full"): Shows the error 'This shift is full' and stops the signup

 - ITracingService: Writes trace logs so you can debug plugins
 - context.Depth :avoids loops

 