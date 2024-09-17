As of `v4.14.10`, you can use Nebula Logger to provide logging capabilities in OmniStudio. This is done by leveraging the included `CallableLogger` Apex class as a remote action to add log entries, save the log, and interact with other parts of Nebula Logger's functionality.

For OmniStudio builders, the included Apex class `CallableLogger` can be used in:
- [`OmniScript` metadata](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_omniscript.htm)
- `OmniIntegrationProcedure` metadata

In both cases, the `CallableLogger` class can be configured as a remote action - depending on which action is being called, some additional inputs may need to be provided. For more details (including what actions are available, and their required inputs), see [the list of available actions](./Dynamically-Call-Nebula-Logger#available-actions) in the `CallableLogger` Apex class.

`TODO` Add omnistudio screenshots for script & IP

### Logging in OmniScripts
First, find & add a remote action element to your OmniScript

![image](https://github.com/user-attachments/assets/8459c7c0-886a-4964-b1a3-35d620216db8)

Within the remote action, there are 2 or 3 items to provide for the action:
1. **Remote Class**: `CallableLogger`
2. **Remote Method**: The name of the action in `CallableLogger`
3. **Extra Payload**: Any additional inputs required for the specified action. Not all actions in Nebula Logger require additional inputs.

![image](https://github.com/user-attachments/assets/99f2ed93-93ec-409f-9db6-4e8b483bc721)

### Logging in Integration Procedures
Similar to OmniScripts, first, find & add a remote action to your Integration Procedure

![image](https://github.com/user-attachments/assets/536e4dff-16c7-4103-9e50-8c023a0457c6)

Within the remote action, there are 2 or 3 items to provide for the action:
1. **Remote Class**: `CallableLogger`
2. **Remote Method**: The name of the action in `CallableLogger`
3. **Additional Input**: Any additional inputs required for the specified action. Not all actions in Nebula Logger require additional inputs.

![image](https://github.com/user-attachments/assets/1295aa54-0cd0-44bb-b083-9dd1bb75001f)
