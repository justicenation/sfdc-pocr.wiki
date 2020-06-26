The **Primary Opportunity Contact Role** app (`Pocr` managed package) provides a workaround for the documented problem where the **Primary** field (`OpportunityContactRole.IsPrimary`) is not available in custom report types. See details in Knowledge Article 000314482: "['Primary' Contact Role field not available in Custom Report Types][1]".

## Quick start

After installing the package, use [Salesforce Data Loader][2] to extract all **Opportunity Contact Role** records using the query below.

```sql
SELECT Id
FROM OpportunityContactRole
WHERE IsPrimary = TRUE
```

Then, take the results of the extract and use Salesforce Data Loader to _update_ all of those Opportunity Contact Role records, mapping just the `Id` field. This will cause the Apex trigger to execute, which will accurately backfill your existing records.

Once this is done, you can create a custom report type with the **Contact Roles** object and add the **Primary Contact** field (`Opportunity.Pocr__IsPrimaryContact__c`) to the report type layout. This field will give you the exact same information as the standard **Primary** field.

## Package installation links

Version | Installation Links
------- | ------------------
v1.0.0  | [Production][4], [Sandbox][5]

## Technical support

Technical support for this app is available through [Tier 9][3] by Justice Nation.

[1]: https://help.salesforce.com/articleView?id=000314482&type=1&mode=1
[2]: https://help.salesforce.com/articleView?id=data_loader.htm&type=5
[3]: https://tier9.justicenation.org/
[4]: https://login.salesforce.com/packaging/installPackage.apexp?p0=04t2E000003kWkiQAE
[5]: https://test.salesforce.com/packaging/installPackage.apexp?p0=04t2E000003kWkiQAE