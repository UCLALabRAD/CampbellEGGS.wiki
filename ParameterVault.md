# Purpose

Upon starting, ParameterVault loads parameters from the registry and stores them in a local [parameter vault](https://github.com/UCLALabRAD/CampbellEGGS/wiki/ParameterVault/#selfparameters).

The registry is permanent (its data will survive even if the LabRAD manager is shut down) while the parameter vault is temporary, with the idea being that the client can load parameters from the registry, use or manipulate their values locally in the vault, and then save all the vault’s values permanently to the registry whenever desired. We will call the value of a parameter in the local parameter vault dictionary the “PV Value” for short.

There are many different “classes” of parameters, and each has its own [expected tuple format](https://github.com/UCLALabRAD/CampbellEGGS/wiki/ParameterVault#full-info-formats), including the specification of various hyperparameters (such as the valid range for the parameter). To keep things simple, we will call the formatted tuple for each parameter, containing the parameter class, hyperparameter values, and parameter value, the parameter’s Full Info. Now, technically speaking, a client can load parameters from or save parameters to the registry from the parameter vault that aren’t in a valid Full Info format, and even when getting or setting PV values they don’t have to be in such a format. However, when ScriptScanner initializes an experiment, it will try to get the parameters that it needs from the parameter vault, and will produce an error if a parameter is received in an invalid format. Thus, this server also supports options for clients to check that the PV value of the parameter one is getting or setting is of a valid format. 


As mentioned, the client may save the current PV values to the registry at any time, but this will also automatically take place when the server is stopped. 

This server also signals all clients whenever a PV value in the vault is changed (except the client who was responsible for changing it).



# Attributes
## Class attributes 
### _registryDirectory_

_List of Strings_

Path in registry, representing the place in the registry to look for collections (subdirectories), which will each be searched through recursively for parameters to load.

### _onParameterChange_
_LabRAD signal_

Signal to be sent to all clients whenever a PV value is set (except for the client who was responsible for setting the value)


## Instance attributes
### _self.listeners_

_Set of LabRAD context-IDs_

Set of clients who are to be alerted when a PV value is set, represented by their unique context IDs (this is always just the list of clients with contexts that haven’t expired)

### _self.parameters_

_Dictionary_

The locally stored parameter vault that only lives as long as the server is running. Keys are the registry paths of each parameter, which are tuples of arbitrary length starting with the parameter’s collection’s name and ending with the parameter’s name. Each key maps to the parameter’s PV value. 

# Handling Events

## Upon Server Starting
Starts with no listeners and no parameters in the vault. Then loads parameters from the permanent registry to the local parameter vault. To do so, searches through all parameter collections, where a collection is just any direct subdirectory of the registry directory specified by the registryDirectory class variable. Any key-value pair found in any collection is treated as a parameter to be loaded. Parameters can be loaded from arbitrarily many levels deep within a collection, with subdirectories within the collections being searched recursively via DFS. A parameter is loaded by adding a key-value pair to self.parameters (the parameter vault). Each key has the format specified in the description of self.parameters, and the corresponding value is the exact value that’s received using the registry’s get() method

## Upon Client Connecting
Adds client’s context ID to self.listeners

## Upon Client Disconnecting
Removes client’s context ID from _self.listeners_

## Server Stopping
Saves the PV values in the vault to the permanent registry in case a client forgot to do so manually by calling the self.saveParametersToRegistry setting.

# Settings
## Set Parameter
### Signature
@setting(0, "Set Parameter", collection='s', parameter_name='s', value='?', full_info='b' (default False) , returns='') 

### Parameters
* _Collection_: The name of the collection (direct subdirectory of _registryDirectory_) from which the parameter to be set was loaded

* _Parameter Name_: The name of the parameter from the aforementioned collection that the client wishes to set to a new value, matching the format of the parameter’s name in the list received from self.get_parameter_names

* _Value_: Value to set the specified parameter to in the parameter vault (not the registry).

* _Full Info_: Indicates whether or not the client has specified the entire PV value in the previous argument, or if they only specified the parameter value. The latter case is used when the client wants the parameter class and hyperparameters to be the same as that specified in the current PV value of the parameter, and thus wants the PV value formatting to be applied automatically to the new parameter value. This latter case also automatically checks that the current PV value is of a valid Full Info format and that new parameter value is consistent with the hyperparameters in the current PV value (see end of PV section for valid full-info tuple formats). Currently, this unfortunately only works if the parameter class is “parameter”, so for other classes this needs to be set to False and the full PV value must be provided.

### Effects
Sets PV value of specified parameter to Value if Full Info is True. Otherwise, goes into PV Value, which is the Full Info for the parameter, and changes the parameter value to Value.

### Returns
None

### Errors
* Specified parameter was not present in the specified collection when parameters were last loaded from registry.
* Set Full Info to False, and current PV value for parameter was not properly formatted and of parameter class “parameter”.
* Set Full Info to False, and value provided by client to set parameter to was not within range specified in the current Full Info tuple for the parameter in the vault.

## Get Parameter
### Signature
@setting(1, "Get Parameter", collection='s', parameter_name='s', checked='b' (default True), returns=['?'])
### Parameters
* _Collection_: The name of the collection (direct subdirectory of registryDirectory) from which the parameter to be set was loaded

* _Parameter Name_: The name of the parameter from the aforementioned collection whose local value the client wishes to receive, matching the format of the parameter’s name in the list received from self.get_parameter_names. 

* _Checked_: Indicates whether or not the client wants to receive an error if the PV value for the parameter is not a correctly formatted Full Info tuple (True), or just wants to receive the PV value regardless of format.


### Returns
If checked was True, the value returned will be only the parameter value, loaded from the parameter’s Full Info tuple in the parameter vault. If False, the value returned will be the entire PV Value.

### Errors
* Specified parameter was not present in the specified collection when parameters were last loaded from registry.
* Checked was True and PV Value for parameter was not in a valid Full Info Format (see end of PV section for valid full-info tuple formats).

## Get Parameter Names
### Signature
@setting(2, "Get Parameter Names", collection='s', returns='*s')
### Parameters
_Collection:_ The name of the collection (direct subdirectory of registryDirectory) whose parameters’ names we want to get a list of. 

### Returns
A list of the names of all parameters we loaded from the specified collection last time we loaded from the registry. A parameter whose key-value pair was loaded from the top-level of the collection will have a name that is just the key. Otherwise, the name will have two pieces separated by a ‘.’, the first being a path to the parameter (not including the collection) with each subdirectory separated by a ‘.’,  and the second being the key. 

## Save Parameters To Registry
### Signature
@setting(3, "Save Parameters To Registry", returns='')

### Effects
Uses the registry’s set() function to save every value in self.parameters (the parameter vault) to the registry, using the corresponding key to recover the location and name of the parameter when it was loaded, and saving it with this same location/name.

### Notes
If the value of the parameter is changed manually in the registry and then this setting is called (or the server is stopped) the value will be overwritten with the PV value, so it’s recommended to always use the PV to set parameters to new values. Also, if a parameter has been deleted manually in the registry and then this setting is called (or the server is stopped), the parameter will be added back to the registry with the current PV value. However, it is safe to manually add an entirely new parameter to the registry and then save the PV to the registry, even if the PV has never loaded the new parameter- the parameter will not be removed from the registry. 

## Get Collections
### Signature
@setting(4, "Get Collections", returns='*s')

### Returns
The names of all collections (direct subdirectories of registryDirectory) from which one or more parameters were loaded the last time parameters were loaded

## Refresh Parameters
### Signature
@setting(5, "Refresh Parameters", returns='')

### Effects
Saves parameters just as “Save Parameters to Registry” does, and then loads parameters just as “Reload Parameters” does.

## Reload Parameters
### Signature
@setting(6, "Reload Parameters", returns='')
### Effects
Loads parameters just as occurs during initialization. However, in the initialization case the PV was empty, and here it probably won’t be. Existing PV values for parameters that still have the same name and location in the registry are overwritten by their registry values, and other parameters will be unaffected. 

### Notes 

The current values for parameters in your PV will be overwritten by their values in the registry if you call this without saving. The “Refresh Parameters” setting saves first, then loads the new values, and is thus safe to use in the event you have manually added a parameter to the registry and want it to show up in the parameter vault.

Less important note but still worth noting- If a parameter is manually removed from the registry and then this setting is called, it will not be removed from the PV (in other words, the size of the PV only grows). Combined with the note about saving parameters to the registry after manual registry changes, this essentially means a parameter cannot be removed from the registry while ParameterVault is running without it being added back on any load or when ParameterVault stops. The same parameter name at two different locations is treated as two completely different parameters, so this means moving a parameter in the registry while the PV is running will likely lead to it existing in both locations.

























# Miscellaneous
## Full Info Formats

Note that hyperparameters must also be consistent (for example, will get an error for class “parameter” if it isn’t the case that min < current value < max).

<img width="642" alt="Screen Shot 2022-10-15 at 5 48 51 PM" src="https://user-images.githubusercontent.com/65141162/196012754-8986f1b4-e483-4914-aff8-14d72c406ec0.png">

