# SPFx List Operations
In this I will explain the methods and their use in the **SPListOperations Class**

## `getInstance()`
- This method was earlier used to create the object of the class as then singleton was implemented. 
- Now that has been removed and this method does not hold much meening as it now just creates a new object. Instead you can use the *new* for the same
```sh
let lstOps:SPListOperations = SPListOperations.getInstance(spHttpClient, webUrl, logSource);
let lstOps:SPListOperations = new SPListOperations(spHttpClient, webUrl, logSource);
```
### Parametrs
  - **spHttpClient**: object to query SharePoint
  - **webUrl**: Url on which site query needs to be executed
  - **logSource**: Logging can be found under same category
### Return
 - **SPListOperation** object
***
## getListBytitle()
- This method returns the list details based on the title passed
```sh
let listOps: SPListOperations = new SPListOperations(this.props.spHttpClient, this.props.weburl, "SPFX");
let listData = await listOps.getListByTitle("Sample");
```
### Parameter
 - **Title**: Title of the target list
### Return
```sh
{
 ok: boolean,     // If the query execution is ok
 exists: boolean, // If the list already exists
 details?:any,    // Details of the created/existing list
 error?: Error    // Error if it occured
}