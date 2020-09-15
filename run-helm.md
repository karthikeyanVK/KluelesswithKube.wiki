In this exercise, you will connect to AKS(kubernetes) and deploy the products and orders api using the Helm chart. Test the deployed code in the post man. By doing this exercise you have completed deploying the product and order api with nginx proxy. You can use this exercise and build your own api building on top of this exercise(sample).

1. Login to azure using the url. https://portal.azure.com

2. Search for the kubernetes you created using the name you created on search bar as below.
    [![(search-kube.png)](search-kube.png)

3. Open the selected AKS and click on the Connect, it will open the command that needs to run in you system.

4. Open the power shell or git bash and then the below commands copied from the slide window as shown in the above image. 

    ```
    az account set --subscription <subscription-id>  //as copied from the portal

    az aks get-credentials --resource-group <yourresourcegroupname> --name <Container Name> //as copied from the portal

    ```
5. You should see the below message which confirms the successful connection of AKS to your system. 

    [![(kube-success-connect.png)](kube-success-connect.png)

6. Navigate to the folder in the powershell(D:\Handson\charts), that contains the helm chart we created.

