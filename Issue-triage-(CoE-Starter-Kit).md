Please check out our documentation:
- [Frequently asked questions and tips](https://learn.microsoft.com/power-platform/guidance/coe/faq)
- [Limitations](https://learn.microsoft.com/power-platform/guidance/coe/limitations)

Below are some frequent questions that are raised on GitHub, and the guidance provided should help you resolve those issues:

# Audit Log issues

## Audit Log connector not working after upgrade

The custom connector needs to be updated after an upgrade to use the connection again. See detailed walkthrough:
- https://github.com/microsoft/coe-starter-kit/issues/1424 
- https://github.com/microsoft/coe-starter-kit/issues/4961

## Audit Log connector authentication failed 

The default identity provider for setting up a custom connector has changed from Azure Active Directory to Generic Oauth2 and needs to be changed when updating the security tab, see details here:
https://github.com/microsoft/coe-starter-kit/issues/4808

# Can't turn on flow with "Attribute 'value' was not found for environment variable 'admin_....'

This means you missed to set an environment variable. You can set the environment variable by opening the CoE Admin Command Center and navigating to the Environment variables screen and updating from there
<IMG  src="https://user-images.githubusercontent.com/55705669/226319740-42d894f2-65e1-4adb-bd98-073fbdc3182f.png"/>

# Connection issues (can't turn on flow, flow fails to run)

Usually an issue like this - either flow run fails or flow can't be turned on. This can happen when there's different people using the kit, e.g. one imported it, the other one turns on the flows and connection references get mixed up.
<IMG  src="https://user-images.githubusercontent.com/120015451/207805854-e445554a-699d-425c-9a07-900ae7fd517c.png"  alt="image"/>

Can you please try going to the Default Solution > Connection references > Filter to the connector that's failing > click on it > make sure they have the user there that you're trying to turn on the flow with
<IMG  src="https://user-images.githubusercontent.com/89584709/207893255-c7f71693-ce68-44b9-8d2d-0e6c76dec152.png"  alt="image"/>

# Why is a Power Automate License required?

A Power Automate license has always been required to run the CoE kit. 

The CoE kit contains flows that run in context of Power Apps (for which a Power Apps license is sufficient), but most of the flows run standalone outside of the context of Power Apps thus a standalone license is required. Some of this may not be enforced in the product, e.g. you will be able to turn on a standalone flow if you only have a Power Apps license but it doesn't follow our license guidance, see here the Power Apps use rights only include execution of cloud flows within the app context
![image](https://user-images.githubusercontent.com/55705669/226404865-802a1abf-648e-4154-8b89-660153c61804.png)

Before the setup wizard, you likely just turned on the flows with your Power Apps license as the above guidance is not enforced today. 

