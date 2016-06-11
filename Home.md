### Welcome to the DynamicsCrmAzureIntegration wiki!

To run this sample, you have to:

1. Import CrmLobIntegrationDemo_1_0_0_0 solution to your Dynamics CRM Online instance
1. Provide Azure Service Bus's namespace and ACS key from your Azure subscription at line number 36 and 38 of Program.cs file in AzureRelayListener project before starting the Azure listener solution/WCF service.
1. Provide valid SQL Server name to the SqlConnection at line number 179 of Program.cs file
1. Open the Service Endpoint "Demo CRM Service Endpoint" in Plugin Registration Tool and configure and verify your Azure settings
1. Update the Service Endpoint ID in the "Unsecure Configuration" section of the SDK message step "AzureAwareCrmPluginDemo.AzureAwarePlugin: Create of account"
1. Setup the TestDb on your SQL Server. You may run the "TestDb schema and data script.sql" file provided in the source code in SQL Server to setup the database quickly.

For detailed instructions and understanding of the Dynamics CRM Azure integration read following blog posts:  
[Dynamics CRM Integration with Azure Service Bus–Part 1](https://technologynotesforyou.wordpress.com/2016/06/11/dynamics-crm-integration-with-azure-service-bus-part-1/)  
[Dynamics CRM Integration with Azure Service Bus–Part 2](https://technologynotesforyou.wordpress.com/2016/06/11/dynamics-crm-integration-with-azure-service-bus-part-2/)