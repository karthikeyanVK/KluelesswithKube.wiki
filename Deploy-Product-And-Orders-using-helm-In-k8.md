In this exercise, you will connect to AKS(kubernetes) and deploy the products and orders api using the Helm chart. Test the deployed code in the post man. By doing this exercise you have completed deploying the product and order api with nginx proxy. You can use this exercise and build your own Helm microservices kube templates.

1. Navigate to the folder in the visual studio code terminal(D:\Handson\charts), that contains the helm chart we created.

2. Open the terminal in the visual studio code.

    ```az login```


4. Enter the credentials on the azure login page that popup.   
   
3. Install AKS Cli using the below command.
   
   ``` az aks install-cli ```

5. Login to azure using the url. https://portal.azure.com

7. Search for the kubernetes you created using the name you created on search bar as below.
    [![(search-kube.png)](search-kube.png)

8. Open the selected AKS and click on the Connect, it will open the command that needs to run in you system.   
       [![(kube-success-connect.png)](kube-success-connect.png)

9.  In the visual studio terminal, execute the below commands copied from the slide window as shown in the above image. 

    ```
    az account set --subscription <subscription-id>  //as copied from the portal

    az aks get-credentials --resource-group <yourresourcegroupname> --name <Container Name> //as copied from the portal

    ```
    
10. You should see the below message which confirms the successful connection of AKS to your system. 

    [![(kube-success-connect.png)](kube-success-connect.png)

11. Install the nginx chart to the kubectl, without this the nginx ingress will not function.

    ``` 
        kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.35.0/deploy/static/provider/cloud/deploy.yaml
        helm repo add nginx-stable https://helm.nginx.com/stable
        helm repo update
        helm install nginx-install-kube nginx-stable/nginx-ingress

    ```


12. Run the below command in the charts folder. 

    ``` helm install petshop-stage . ```

13. You should see below message, if your helm has successfully run.

    [![(helmkubesuccess.png)](helmkubesuccess.png)

14. Run the below command to check the pods being created successfully and in running state.

    ```kubectl get all --selector app=aspnet3core```

15. Find the IP of the ingress controller to test the products and order.
    
    ```kubectl get ingress```

16. Use the postman(already opened to test docker instances) and change the localhost to the IP and check the orders and products api works fine.





