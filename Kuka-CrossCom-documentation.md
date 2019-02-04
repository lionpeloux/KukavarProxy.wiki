With the method `addVariable` variable names can be passed to the class. These are then stored in a list and logged on for cyclic reading from the KRC. As soon as a value changes for a variable, the method `OnSetInfo` (see formula 6) is called and the current value is noted in the list. A maximum of `55` variables are possible for simultaneous monitoring. If too many variables are logged in, the method 'OnError' is called and the corresponding error number is returned.

```C#
// ***************************************************************** 
// Add variable for cyclic update
// Danger!!! A maximum of 55 variables can be observed
// ***************************************************************** 

public void addVariable(string sVariable)
{
    Debug.Print("--- addVariable " + (lVariable.Count + 1).ToString()); 
    if (lVariable.Count < 55)
    {
        // enter variable in list
        lVariable.Add(new Data(sVariable, "0", "INT", lVariable.Count + 1));

        // Feedback on variable change
        ICKCallbackVar CallBackVar = this; 

        // Log in to KRC
        itfAsyncVar.SetInfo((ICKCallbackVar)this,lVariable.Count, sVariable, iCycleTime); 
    }
    else
    {
        Debug.Print("Max. Number of variables (55) reached");
    }
}
```