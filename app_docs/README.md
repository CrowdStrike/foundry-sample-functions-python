# Foundry Sample with Python Functions

This sample is designed to show how to use Python Functions in Falcon Foundry. It contains a few capabilities:

1. Python functions:

   - **hello**: Simple greeting service
   - **host-details**: Uses FalconPy to get Host details
   - **servicenow**: Uses FalconPy to invoke an API Integration
   - **log-event**: Uses FalconPy to store data in a collection

2. Test workflows to invoke each function.
3. A UI extension on **Endpoint security** > **Endpoint detections** that can be used to call the `hello` function.

## Prerequisites

- **Falcon Foundry, Falcon Insight XDR, Falcon Next-Gen SIEM, or Charlotte Agentic SOAR.** Any one of these [lets you install Foundry apps](https://docs.crowdstrike.com/access?ft:originId=y3b1305d). The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month.
- **Scopes.** The app asks for **Hosts: read** (`devices:read`), which the host-details function uses to look up a host by its ID.
- **Roles.** Installing needs App User, App Developer, or Falcon Administrator. The app defines no roles of its own, so anyone in your CID can run its workflows and use the hello extension once it's installed.
- **ServiceNow (optional).** The install asks for a ServiceNow instance name, username, and password for the ServiceNow API integration. Fake values let the install finish, but the servicenow function won't work with them. See ServiceNow API Configuration below.

## ServiceNow API Configuration

When you install this app, you will be prompted for ServiceNow credentials. You can create a developer account at <https://developer.servicenow.com>. Your configuration should look similar to the following. 

![ServiceNow Configuration](images/snow.png)

A new developer instance's `admin` account won't work here. Recent ServiceNow releases block Basic Authentication API calls from users who can log in to the UI, even when the password is correct. Create a separate user in your instance, check **Web service access only** on its user record, and give it the `itil` role so it can create incidents. Then enter that user's credentials when you install the app.

> **TIP**: If you'd rather not create an account, just fill in fake values when installing. You won't be able to test the ServiceNow API integration nor invoke the servicenow function if you use fake values.

## Usage

After installing the app, go to **Fusion SOAR** > **Workflows** to see the test workflows for functions. Execute the **Test hello function** workflow to ensure it works. To execute the **Test host-details function** workflow successfully, enter a **Host ID** that matches a host in your CID. 

To see the UI extension, go to **Endpoint security** > **Endpoint detections** and click on a detection. Look for the **hello** panel on the right. Click to expand, enter a name, and click the **Say Hello** button.

![The hello extension in a detection's side panel, which greets the signed-in user and sends a name to a Python function](images/hello-extension.png)

The source code for this app can be found on GitHub: <https://github.com/CrowdStrike/foundry-sample-functions-python>. 
