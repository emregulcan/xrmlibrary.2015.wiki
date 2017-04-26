# Code Examples


## Common Methods
Before use methods below you should init **[CommonHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/Common/CommonHelper.cs)**

`CommonHelper helper = new CommonHelper(_organizationService);`


### Assign record
`helper.Assign(PrincipalType.SystemUser, Guid.Parse("Systemuser ID"), "Record logical name", Guid.Parse("Record Id"));`


### Associate records
`EntityReferenceCollection erc = null; //Your related entities`

`helper.Associate(Guid.Parse("Main record Id"), "Main record logical name", erc, "Relation name");`

or you can prepare an ID list `List<Guid>` and pass it to parameters

`helper.Associate(Guid.Parse("Main record Id"), "Main record logical name", idList, "Related entity logical name", "Relation name");`


### Disassociate records
`EntityReferenceCollection erc = null; //Your related entities`

`helper.Disassociate(Guid.Parse("Main record Id"), "Main record logical name", erc, "Relation name");`

or you can prepare an ID list `List<Guid>` and pass it to parameters

`helper.Disassociate(Guid.Parse("Main record Id"), "Main record logical name", idList, "Related entity logical name", "Relation name");`


### Delete records
`helper.Delete(Guid.Parse("Record Id"));`


### Retrieve (get) records 
`QueryExpression query = new QueryExpression();`
`helper.Get(query);`

`helper.Get("fetchxml");`

`helper.Get(Guid.Parse("Record Id"), "attribute1", "attribute2", "...");`


### Merge records
`helper.Merge(CommonHelper.MergeEntity.Account, Guid.Parse("Master record Id"), Guid.Parse("Subordinated record Id"), new Entity());`


### Share record
`helper.Share(PrincipalType.SystemUser, helper.RemoveShare(PrincipalType.SystemUser, Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id")), AccessRights.CreateAccess);`


### Modify sharing
`helper.ModifyShare(PrincipalType.SystemUser, Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id"), AccessRights.WriteAccess | AccessRights.ReadAccess);`


### Remove sharing
`helper.RemoveShare(PrincipalType.SystemUser, Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id"));`


### Update state / status
_Before use this method be sure to use correct statecode - statuscode values_

`helper.UpdateState(Guid.Parse("Record Id"), "Record logical name", 0, 1);`



## Organization Methods
Before use methods below you should init **[OrganizationHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/Administrator/OrganizationHelper.cs)**

`OrganizationHelperhelper helper = new OrganizationHelper(_organizationService);`


### Retrieve business unit (department) Id
`helper.GetBusinessUnitId();`


### Retrieve organization id
`helper.GetOrganizationId();`


### WHOAMI request
`helper.WhoAmI();`



## BusinessUnit (Department) Methods
Before use methods below you should init **[BusinessUnitHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/Administrator/BusinessUnitHelper.cs)**

`BusinessUnitHelper helper= new BusinessUnitHelper(_organizationService);`


### Enable / Disable
`helper.Enable(Guid.Parse("Business Unit Id"));`

`helper.Disable(Guid.Parse("Business Unit Id"));`


### Set parent business unit
`helper.SetParent(Guid.Parse("Business Unit Id"), Guid.Parse("PARENT Business Unit Id"));`



## SystemUser Methods
Before use methods below you should init **[SystemUserHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/Administrator/SystemUserHelper.cs)**

`SystemUserHelper helper= new SystemUserHelper(_organizationService);`


### Enable / Disable 
`helper.Enable(Guid.Parse("Systemuser Id"));`

`helper.Enable(@"domain\username");`

`helper.Disable(Guid.Parse("Systemuser Id"));`

`helper.Disable(@"domain\username");`


### Retrieve systemuser id (GUID)
_This retrieves the Id for the currently logged on user or the user under whose context the code is running._

`helper.GetId();`

Also you can retrieve specified Systemuser Id

`helper.GetId(@"domain\username");`


### Change business unit (Department)
`helper.ChangeBusinessUnit(Guid.Parse("Systemuser Id"), Guid.Parse("Business Unit Id"));`


### Re-assign all owned object to other principal (Systemuser or Team)
`helper.ReAssignOwnedObjects(Guid.Parse("Systemuser Id"), PrincipalType.SystemUser, Guid.Parse("Other Systemuser Id"));`

`helper.ReAssignOwnedObjects(Guid.Parse("Systemuser Id"), PrincipalType.Team, Guid.Parse("Team Id"));`


### Remove systemuser's manager
`helper.RemoveParent(Guid.Parse("Systemuser Id"));`


### Has AccessRights on specified record
`helper.HasAccessRight(Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id"));`


### Retrieve AccessRights on specified record
`helper.GetAccessRights(Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id"));`


### Has role
`helper.HasRole(Guid.Parse("Systemuser Id"), Guid.Parse("Role Id"));`

`helper.HasRole(Guid.Parse("Systemuser Id"), "Role name");`


### Add role
`helper.AddRole(Guid.Parse("Systemuser Id"), Guid.Parse("Role Id"));`


### Remove existing role
`helper.RemoveRole(Guid.Parse("Systemuser Id"), Guid.Parse("Role Id"));`


### Get all systemusers by business unit (department) id
`helper.GetByBusinessUnitId(Guid.Parse("Business Unit Id"));`



## Team Methods
Before use methods below you should init **[TeamHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/Administrator/TeamHelper.cs)**

`TeamHelper helper= new TeamHelper(_organizationService);`


### Add member(s) to team
`helper.AddMember(Guid.Parse("Team Id"), Guid.Parse("Systemuser Id"));`

or you can prepare an ID list List<Guid> and pass it to parameters

`helper.AddMember(Guid.Parse("Team Id"), idList);`


### Remove member(s) from team
`helper.RemoveMember(Guid.Parse("Team Id"), Guid.Parse("Systemuser Id"));`

or you can prepare an ID list List<Guid> and pass it to parameters

`helper.RemoveMember(Guid.Parse("Team Id"), idList);`


### Convert team to accessteam
`helper.ConvertToAccessTeam(Guid.Parse("Team Id"));`


### Change parent (business unit)
`helper.ChangeParent(Guid.Parse("Team Id"), Guid.Parse("Business Unit Id"));`


### Has AccessRights on specified record
`helper.HasAccessRight(Guid.Parse("Team Id"), "Record logical name", Guid.Parse("Record Id"));`


### Retrieve AccessRights on specified record
`helper.GetAccessRights(Guid.Parse("Systemuser Id"), "Record logical name", Guid.Parse("Record Id"));`


### Retrieve privileges
`helper.GetPrivileges(Guid.Parse("Team Id"));`



## Queue / QueueItem Methods
Before use methods below you should init **[QueueHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/BusinessManagement/QueueHelper.cs)** or **[QueueItemHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/BusinessManagement/QueueItemHelper.cs)** 

`QueueHelper helper = new QueueHelper(_organizationService);`

`QueueItemHelper itemhelper = new QueueItemHelper(_organizationService);`


### Add principal (systemuser or team) to queue
`helper.AddPrincipalToQueue(Guid.Parse("Queue Id"), PrincipalType.SystemUser, Guid.Parse("Sustemuser Id"));`


### Get queue information by systemuser Id
`helper.GetBySystemUserId(Guid.Parse("Sustemuser Id"));`


### Add item to queue
`itemhelper.AddToQueue("record logical name", Guid.Parse("Record Id"), Guid.Parse("Queue Id"));`


### Pick item from queue
`itemhelper.PickFromQueue(Guid.Parse("Queue Id"), Guid.Parse("Sustemuser Id"));`


### Move to other queue
`itemhelper.MoveToQueue("record logical name", Guid.Parse("Record Id"), Guid.Parse("Source Queue Id"), Guid.Parse("Destination Queue Id"));`


### Release item
`itemhelper.Release(Guid.Parse("Queue item Id"));`


### Remove queue
`itemhelper.Remove(Guid.Parse("Queue Id"));`



## Timezone Methods
Before use methods below you should init **[TimezoneHelper](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/BusinessManagement/TimezoneHelper.cs)** 

`TimezoneHelper helper = new TimezoneHelper(_organizationService);`


### Retrieve all timezone data (with specified [locale Id](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/BusinessManagement/TimezoneHelper.cs#L28-L166))
`helper.GetAllTimezoneData(TimezoneHelper.LocaleId.Turkish_Turkey);`


### Convert UTC time to locale (by systemuser settings or specified [timezone code](https://github.com/emregulcan/xrmlibrary.2015/blob/master/XrmLibrary.EntityHelpers/BusinessManagement/TimezoneHelper.cs#L183-L319))

`helper.GetLocalTimeFromUTCTime(DateTime.UtcNow);`

`helper.GetLocalTimeFromUTCTime(DateTime.UtcNow, Guid.Parse("Systemuser Id"));`

`helper.GetLocalTimeFromUTCTime(DateTime.UtcNow, (int)TimezoneHelper.TimezoneCode.S_04H_PACIFIC_SA_STANDARD_TIME_Santiago);`