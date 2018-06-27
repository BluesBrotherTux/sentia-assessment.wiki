# Road to solution Sentia assessment

## Summary:
This is a detailed blog while performing the tasks for the technical assessment for Sentia. It includes my thoughts, assumptions and decisions. As Tim being a man of little words, I can imagine it might be too extended. I approached the request for a roadmap as being a cookbook recipe that can be followed.

This task, my first encounter with Azure configuration, has been a rollercoaster-ride. Feelings of joy were followed by frustration. Success was followed by failure. It took more time than I’ve estimated at forehand, especially I struggled with the policy configuration. Occasionally stepping aside, taking a break and leave the problem as is helps to refresh my thoughts and regain a clear view to solve it. Having another technical assessment to do as well, I’ve decided to stick close to the tasks requested and not to extend nor enhance.

In the end I’ve succeeded in most tasks and created an alternative solution for the task I failed. I hope it’s sufficient because this is what I like and want to do.

## Objectives:
Create a deployment script, using template and parameter files, to deploy below-listed items, in a secure manner, to the Azure subscription:
* 	a Resource Group in West Europe
* 	a Storage Account in the above created Resource Group, using encryption and a unique name, starting with the prefix 'sentia'
* 	a Virtual Network in the above created Resource Group with three subnets, using 172.16.0.0/12 as the address prefix
* 	Apply the following tags to the resource group: Environment='Test', Company='Sentia'
* 	Create a policy definition using the REST API to restrict the resourcetypes to only allow: compute, network and storage resourcetypes
* 	Assign the policy definition using the REST API to the subscription and resource group you created previously

Deliverable:
*	Provide us with a public GitHub repository containing the assignment.

## Start point:
Interesting read ups provided by Tim

[https://git-scm.com/book/en/v2/Getting-Started-Git-Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

[http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1](http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1)

[https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview)

Follow links reading of Azure Resource Manager Documentation [Overview](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview) and [Get started](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-create-first-template)

Noticed the description of first template were the first steps into desired task of the assessment. So instead of continue reading I set up my PC and accounts with the required tools.

First thought was to create templates and parameter files to provide the resource group, storage account, virtual network and policy definition by doing a step-by-step atomic git-committed development of the environment. 


### Problem:
Creating a ResourceGroup is done with PowerShell cmd or with Azure CLI, not templated. Googling for a solution I came across [Step-By-Step: Export a Resource Group as an ARM Template](https://blogs.technet.microsoft.com/canitpro/2016/04/25/step-by-step-export-a-resource-group-as-an-arm-template/) and [Export an Azure Resource Manager template from existing resources](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-manager-export-template).
From this I learned I can export a configured ResourceGroup into templates and parameter files. So, no need for a fully git-committed development. Instead I chose to configure Azure in the portal and export that solution.
### Steps:
Login into Azure portal

**Resource groups**, + Add, Create
* 	Resource group name: sentia-assessment-ejvd
* 	Subscription: Free Trial
* 	Resource group location: West Europe
Resource groups, Open sentia-assessment-ejvd, create tags for environment, company. Added also purpose and applicant.

First attempt **creation Storage accounts** failed. 2 reasons:
* 	In Azure portal I cannot define a unique Storage account name as described by [use uniqueString() function to generate unique names for resources in ARM template](https://www.codeisahighway.com/use-uniquestring-function-to-generate-unique-names-for-resources-in-arm-template/). Within the ‘Automation options’ next to the Create button I cannot edit the template. Saved template to Dashboard. In Open Home, storageaccounttemplate, Edit a window pops up named General which allows me to alter the description. But I fail being able to alter the content of the template until the next day when I realize that I need to select the ARM Template part within the Edit window. I cannot rethink why I couldn’t edit the ARM Template the night before.
* 	Configure virtual networks stays grayed out. Error message: The current subscription and location does not support ‘Microsoft.Storage’ service endpoints. Googling and Bing search with this error both refer only to Azure virtual network service endpoints.


Decided to **configure Virtual networks** first before continuing with Storage accounts. Calculate required IP ranges used [Subnet Calculator - IP Calculator](http://www.t1shopper.com/tools/calculate/ip-subnet/)

[List of Networks for the 172.16.0.0/12 network (subnet mask 255.240.0.0)](https://drive.google.com/file/d/1C99xK_rImyJD-wgbERBiS_i9N_5vM2MJ/view?usp=sharing)

Virtual networks, Create, 
* 	Address space: 172.16.0.0/12
* 	Resource group: Use existing 
* 	Location: West Europe because that matches with my locality
* 	Subnet Name: subnet-one for ease of distinction between the three required
* 	Address range: 172.16.0.0/18
* 	DDoS protection: Basic because Standard requires a premium account
* 	Service endpoints: Disabled due to limitations mentioned by [Virtual Network Service Endpoints](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
* 	Create

Dashboard, Open Resources VN_sentia-assessment-ejvd, Subnets, Add tags for environment, company, purpose and applicant.

Dashboard, Open Resources VN_sentia-assessment-ejvd, Subnets, Add +Subnet
* 	Subnet Name: subnet-two 
* 	Address range: 172.16.64.0/18
* 	Network security group: None because only one available
* 	Route table: None because only one available
* 	Services: Select Microsoft.Storage
* 	OK

Dashboard, Open Resources VN_sentia-assessment-ejvd, Subnets, Add +Gateway Subnet (to restrict access to virtual networks only via a secured jump host/bastion)
* 	Subnet Name: GatewaySubnet (not modifiable) 
* 	Address range: 172.16.128.0/29
* 	Route table: None because only one available
* 	Services: 0 selected
* 	OK

Alter subnet-one to add Service endpoint select all services

**Storage accounts, Create**. Used [Azure Storage Overview pricing](https://azure.microsoft.com/en-us/pricing/details/storage/), [Azure Storage account options](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-options) for my decisions.
* 	Deployment model: Resource manager because new application and latest features
* 	Account kind: StorageV2 because new account
* 	Location: West Europe because that matches with my locality
* 	Replication: LRS because that is the cheapest
* 	Performance: Standard (default)
* 	Access tier: Hot (default)
* 	Secure transfer required: Enabled because the assessment requires using encryption for the storage account. Having the data encrypted while at rest in the cloud IMHO that does imply encryption data in transit.
* 	Resource group: Use existing 
* 	Configure virtual networks: Enabled because that will grant exclusive access to this storage account from the specified virtual network and subnets.
* 	Virtual network: use existing VN_sentia_assessment_ejvd
* 	Subnets: Select subnet-one and subnet-two
* 	Automation options, Save as template

Open just created template, Edit ARM Template to set unique name by using the Prefix and uniqueString(), Save the template and deploy

Custom deployment, Edit parameters file, Check settings, Agree to terms, Purchase. Wait for the Deployment Succeeded notification and smile

Dashboard, Open Resources the just deployed StorageAccount, Add tags for environment, company, purpose and applicant. 


**Create a policy definition using the REST API** to restrict the resourcetypes to only allow: compute, network and storage resourcetypes. Tried to define a policy definition that could handle a check on ProviderNamespace to match the resourceType used like Microsoft.Compute/* or Microsoft.Network/* or Microsoft.Storage/*. I did succeed in creating a policy definition and assignment by using the REST API, but the functionality of the solution is not what is intended. I still need to use the checkboxes in the portal to manually select all 99 separate resource types. So it fails on flexibility and robustness. If a resource type is added by Microsoft to the ProviderNamespace it is also excluded from provisioning. I’ve spent hours to come up with a fix but I’ve got no clue. This is one of the reasons why I like to work in a team so I’m able to talk to colleagues for sparring.  The steps I’ve tried are:

>[Create a policy definition with REST API](https://docs.microsoft.com/en-us/azure/azure-policy/create-manage-policy#create-a-policy-definition-with-rest-api), Open Try it >_  URL-link does not work in Chrome nor FireFox, instead used [Policy Definitions - Create Or Update](https://docs.microsoft.com/en-us/rest/api/resources/policydefinitions/createorupdate), Open Try it >_  REST API shell command and connect to my account.

>(PUT [https://management.azure.com/subscriptions/%7bsubscriptionId%7d/providers/Microsoft.Authorization/policyDefinitions/%7bpolicyDefinitionName%7d?api-version=2018-03-01](https://management.azure.com/subscriptions/%7bsubscriptionId%7d/providers/Microsoft.Authorization/policyDefinitions/%7bpolicyDefinitionName%7d?api-version=2018-03-01))

> Used [Allowed resource types sample template](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/allowed-res-types) and [Enforce like pattern for naming conventions](https://docs.microsoft.com/en-us/azure/azure-policy/scripts/enforce-like-pattern) to create the body restrictResourceTypesPolicyDefinition.json and Run >,

> * Body:

>> `{
  "properties": {
    "displayName": "Restrict resourceType for subscription",
    "description": "Restrict resourceTypes for subscription to compute, network and storage",
    "metadata": {
      "assignedBy": "Ernst"
    },
    "policyDefinitionId": "/subscriptions/dd702314-37de-4391-9f9f-dab31d2372ff/providers/Microsoft.Authorization/policyDefinitions/sentiaRestrictResourceTypesPolicy",
    "parameters": {
      "namePattern": {
        "value": "Microsoft.Compute"
      }
    }
  }
}
`

> Response Code: 201	Check in Azure portal, Home > Policy Definitions and look at Authoring Definitions!  PolicyDefinition is created. Exit focus mode

> **Assign policy** to subscription and resource group

> [Policy Assignments - Create](https://docs.microsoft.com/en-us/rest/api/resources/policyassignments/create), Open Try it >_  REST API shell command and connect to my account.

>(PUT [https://management.azure.com/%7bscope%7d/providers/Microsoft.Authorization/policyAssignments/%7bpolicyAssignmentName%7d?api-version=2018-03-01](https://management.azure.com/%7bscope%7d/providers/Microsoft.Authorization/policyAssignments/%7bpolicyAssignmentName%7d?api-version=2018-03-01) )



> * Scope: /subscriptions/dd702314-37de-4391-9f9f-dab31d2372ff
> * policyAssignmentName: sentiaRestrictResourceTypes2Subscription

***

To stay within reasonable time limits to come up with a solution instead I’ve used the portal to use the built in policy definition Allowed resource types to assign to subscription and resourceGroup. 


**Export solution**:
Resource Groups, select sentia-assessment-ejvd, Settings, Automation script

From this I learned that this export is a rigid template to rebuild this exact deployment. Everything is back hard-coded, lost the variables and the uniqueString(). And it lacks the set of policy definition and assignment. 

Download, unzip. 

Fix locally template.json and parameters.json to redo the steps for unique identifier, variables and parameters. Luckily I saved the storageaccounttemplate so I have the reference available for these modifications. A few hurdles further I’m finally entering the stage of debugging using the deploy.ps1 created with the export. Had to fix several interpunction flaws and a missed renaming of a parameter. Also reordered the subnets and added parameters for the network configuration.

Nice to notice that the error-stack is small, to the point and referencing the line and column number where the error has occurred. Debug was relatively easy to get things fixed.

Another nice feature of deploy.ps1 is the automatic creation of a resourceGroup if that does not exist already. You only need to provide a location for it. It ends with a successful deploy mentioning ProvisioningState       : Succeeded

Check the portal and see all resources templated are available as desired.

Although I failed to create a single policy definition by REST API shell I still need to assign that policy to the subscription and resourceGroup. Instead I chose to create 3 separate policy definitions within the portal for compute, network, storage, and an Initiative definition to merge those 3 into a single assignable policy.

[Policy Assignments - Create](https://docs.microsoft.com/en-us/rest/api/resources/policyassignments/create), Open Try it >_  REST API shell command and connect to my account. 

(PUT [https://management.azure.com/%7bscope%7d/providers/Microsoft.Authorization/policyAssignments/%7bpolicyAssignmentName%7d?api-version=2018-03-01](https://management.azure.com/%7bscope%7d/providers/Microsoft.Authorization/policyAssignments/%7bpolicyAssignmentName%7d?api-version=2018-03-01))

* 	Scope: /subscriptions/dd702314-37de-4391-9f9f-dab31d2372ff
* 	policyAssignmentName: Allowed resources for Sentia assessment
* 	Body:
>> `{
  "properties": {
    "displayName": "Allowed resources for Sentia assessment",
    "description": "Allowed resources for Sentia assessment Compute, Network and Storage",
    "metadata": {
      "assignedBy": "EJvD"
    },
    "policyDefinitionId": "/subscriptions/dd702314-37de-4391-9f9f-dab31d2372ff/providers/Microsoft.Authorization/policySetDefinitions/1e990246-58b2-43b4-a202-585bffca71ac"
  }
}
`

Response Code: 201 Succeeded


## Testing:

From checking the Policy, Compliance I discovered I’ve shot myself in the foot, 99 Non-compliant resources within my subscription. Wasn’t even allowed to alter the policy definition anymore. Luckily, I still could delete the policy assignment and gain back control.

Redesigned the Policy Definition for compute, network and storage from a 'not-in-list--Deny' setup to a 'in-list--Audit' setup. Added a fourth Policy Definition, Builtin Allowed Resource Type to the Policy Initiative for the denial of the other resources. 

This complex Policy setup delivers the intended scope. It denies me to create resources outside compute, network or storage, but the 'in-list--Audit' configuration also leads to Non-compliant notifications for allowed resources. I am surprised that audited resources are considered as being Non-compliant. I decided to stick with this solution because in my view having an audit on allowed resources is good to keep track of the use of all resources used.

Tested three scenarios:
* created a SQL database before I reassigned the policy initiative to my subscription. I checked the compliance to see if I get a deny warning for the DB server and database. At first I've got no warnings for neither presence. That confused me a lot. Thought I needed to redesign the policy setup again. Deleted the database resources and checked the compliance again. And all of a sudden the database and DB server appeared as Non-compliant resources. Turns out there is a huge delay in the policy checks, confusing and annoying! But necessary to keep that in mind for next time.
* create a SQL database with the policy initiative assigned is denied. The error message shows that the policy setup disallows the creation of a database.
* create a virtual machine that uses the storage and network configured. This is allowed but audited.



## Finish:
Commit code to Github and finish this Wiki
