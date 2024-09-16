As of `v4.14.10`, you can use Nebula Logger to provide logging capabilities in OmniStudio. This is done by leveraging the included `CallableLogger` Apex class as a remote action to add log entries, save the log, and interact with other parts of Nebula Logger's functionality.

For OmniStudio builders, the included Apex class `CallableLogger` can be used in:
- [`OmniScript` metadata](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_omniscript.htm)
- `OmniIntegrationProcedure` metadata

In both cases, the `CallableLogger` class can be configured as a remote action - depending on which action is being called, some additional inputs may need to be provided. For more details (including what actions are available, and their required inputs), see [the list of available actions](../Dynamically-Call-Nebula-Logger#available-actions) in the `CallableLogger` Apex class.

`TODO` Add omnistudio screenshots for script & IP