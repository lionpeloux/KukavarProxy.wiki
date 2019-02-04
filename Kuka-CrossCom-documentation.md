Credits goes to :  
> Ein lernender KUKA Roboter am Beispiel eines inversen Pendels

### Method : login and read variables

With the method `addVariable` variable names can be passed to the class. These are then stored in a list and logged on for cyclic reading from the KRC. As soon as a value changes for a variable, the method `OnSetInfo` (see snippet 6) is called and the current value is noted in the list. A maximum of `55` variables are possible for simultaneous monitoring. If too many variables are logged in, the method 'OnError' is called and the corresponding error number is returned.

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
_Code Snippet 7 : Public method for registering variables_


```C#
void ICKCallbackVar.OnSetInfo(int Nr, string Value) {
    Debug.Print(" --- OnSetInfo");
    lVariable[Nr - 1].Value = Value;
}
```
_Code Snippet 6 : Callback for Event SetInfo_

### Method : write variable

The method `setVariable` (see snippet 8) can be used to describe a variable from the list with a value. If a variable has been set, successful writing is confirmed with the callback method `OnSetVar`.
If the variable is write-protected or the value to be written is invalid, this is reported via the method `OnError`.

```C#
// ***************************************************************** 
// Set variable value
// ***************************************************************** 
public void setVariable(string sVariable, string sValue)
{
    // Feedback on variable change
    ICKCallbackVar CallBackVar = this; 
    Data myData = lVariable.Find(delegate(Data d) {return d.Variable == sVariable;});
    itfAsyncVar.SetVar(CallBackVar, myData.Number, myData.Variable, sValue);
}
```

_Code Snippet 8 : Method for writing variables_
