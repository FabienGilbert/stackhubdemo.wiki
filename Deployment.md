# Deployment Instructions

1. Edit ARM parameter file `azuredeploy.parameters.json`
    - Deployment prefix that precedes all resource names.
    - Address prefixes (VNET Address prefix, subnets, static server IP addresses). Example address plan:

        <table>
            <tr><th>Supernet</th><th>VNET Address Space</th><th>Subnet Name</th><th>Subnet Prefix</th></tr>
            <tr><td rowspan="6">172.25.98.0/23</td><td rowspan="5">172.25.98.0/24</td><td>Gateway</td> <td>172.25.98.0/27</td></tr>
            <tr>                                                                      <td>ADDS</td>    <td>172.25.98.32/27</td></tr>
            <tr>                                                                      <td>ADFS</td>    <td>172.25.98.64/27</td></tr>
            <tr>                                                                      <td>WAP</td>     <td>172.25.98.96/27</td></tr>
            <tr>                                                                      <td>JUMP</td>    <td>172.25.98.128/27</td></tr>
            <tr>                                   <td>Other existing VNETs</td>      <td></td>        <td></td></tr>
        </table>

    - Tag values.
    - Azure AD Object Id (group or user) that gets full access to the Key Vault access policy.
    - VM SKU.
    - Name of Active Directory Forest to be created.    

2. Run a local PowerShell session with the Az Stack modules installed. See [this](https://docs.microsoft.com/en-us/azure-stack/operator/powershell-install-az-module?view=azs-2008#4-connected-install-with-internet-connectivity) to find out how to install the modules for Stack.
3. Connect to the desired tenant `Connect-AzAccount -Environment AzureStack`
4. Run `deploy.ps1`
5. Follow-up manual steps:
    - RDP into the Jump Server with the domain admin credentials (from Key Vault)
    - [Configure the Certification Authority](CA-Configuration)
    - [Configure ADFS and WAP](ADFS-Configuration)

The diagram below depicts how the PowerShell script and ARM template deploy the resources.

# Deployment Diagram

![DeploymentDiagram](media/deploymentDiagram.PNG)