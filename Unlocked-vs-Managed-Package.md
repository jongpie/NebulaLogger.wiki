Nebula Logger is available as both an [2GP unlocked package](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_intro.htm) and a [2GP managed package](https://developer.salesforce.com/docs/atlas.en-us.pkg2_dev.meta/pkg2_dev/sfdx_dev_dev2gp.htm). The metadata is the same in both packages, but there are some differences in the available functionality & features. All examples in the documentation are for the unlocked package (no namespace) - simply add the `Nebula` namespace to the examples if you are using the managed package.

In general, the unlocked package is typically recommended - but both both options have their pros & cons. For many teams, using the managed package is the better choice - selecting the right choice for your team will depend on things like your org's existing metadata, how much control you want over Nebula Logger's metadata, and if certain features are critical for your team.

<table>
    <thead>
        <tr>
            <th></th>
            <th>Unlocked Package (Recommended)</th>
            <th>Managed Package</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Namespace</td>
            <td>None/no namespace - note that because there is no namespace, if you already have existing metadata in your org with the same API name as any of Nebula Logger's metadata, the package installation will fail / you won't be able to use the unlocked package.<br /><br />All of Nebula Logger's metadata contains the word <code>Log</code> in it somewhere (e.g., <code>Logger</code> and <code>FlowLogEntry</code> Apex classes, <code>Log__c</code> and <code>LogEntry__c</code> objects, etc.). If you do <strong>not</strong> have any of your own metadata with <code>Log</code> in the name, then you should be able to install the unlocked package in your org.</td>
            <td><code>Nebula</code> - Apex references will include the namespace like <code>Nebula.Logger.saveLog()</code>, along with object & field names like <code>Nebula__Log__c.Nebula__TransactionId__c</code>, etc. You should never encounter naming collision issues with Nebula Logger's metadata.</td>
        </tr>
        <tr>
            <td>Future Releases</td>
            <td>Faster release cycle: new patch versions are released (e.g., <code>v4.4.x</code>) for new enhancements & bugfixes that are merged to the <code>main</code> branch in GitHub</td>
            <td>Slower release cycle: the managed package only receives new minor versions (e.g., v4.x). It now follows Salesforce's release cycle - it will have 3 planned releases/year (Spring, Summer, and Winter releases). You can reference <a href="https://github.com/jongpie/NebulaLogger/milestones">the list of milestones</a> to see what's planned for each release.</td>
        </tr>
        <tr>
            <td>Viewing & Editing Metadata</td>
            <td>All of Nebula Logger's metadata is fully viewable & editable for system admins - unlocked packages without a namespace allow you to see everything & make any changes you'd like to make to the included metadata/code.</td>
            <td>Some metadata is hidden, obfuscated, or set to read-only - Salesforce automatically does this to certain metadata in any/every managed package. For example, you cannot see or edit any of the Apex classes included in Nebula Logger's managed package. For some teams, this is not a concern - for other teams that either want more control, or have audit requirements for all code running in their org, this behavior can be a reason to choose the unlocked package instead.</td>
        </tr>
        <tr>
            <td>Public & Protected Apex Methods</td>
            <td>Any <code>public</code> and <code>protected</code> Apex methods are subject to change in the future - they can be used, but you may encounter deployment issues if future changes to <code>public</code> and <code>protected</code> methods are not backwards-compatible</td>
            <td>Only <code>global</code> methods are available in managed packages - any <code>global</code> Apex methods available in the managed package will be supported for the foreseeable future</td>
        </tr>
        <tr>
            <td>Apex Debug Statements</td>
            <td><code>System.debug()</code> is automatically called - the output can be configured with <code>LoggerSettings__c.SystemLogMessageFormat__c</code> to use any field on <code>LogEntryEvent__e</code></td>
            <td>Requires adding your own calls for <code>System.debug()</code> due to Salesforce limitations with managed packages</td>
        </tr>
        <tr>
            <td>Logger Plugin Framework</td>
            <td>Leverage Apex or Flow to build your own "plugins" for Logger - easily add your own automation to the any of the included objects: <code>LogEntryEvent__e</code>, <code>Log__c</code>, <code>LogEntry__c</code>, <code>LogEntryTag__c</code> and <code>LoggerTag__c</code>. The logger system will then automatically run your plugins for each trigger event (BEFORE_INSERT, BEFORE_UPDATE, AFTER_INSERT, AFTER_UPDATE, and so on).</td>
            <td>This functionality is not currently available in the managed package, but it's on the roadmp - see <a href="https://github.com/jongpie/NebulaLogger/issues/704">issue #704</a> for more details.</td>
        </tr>
    </tbody>
</table>
