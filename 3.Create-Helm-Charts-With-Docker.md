Once the prerequisites is set, you will create the docker file that is needed for the workshop. You will create Orders and products docker image and upload in docker hub as public repository and use them in our HELM Chart.

1. Create a folder named Handson in your D:\KluelessPetshop drive

2. Create a folder named Chart inside D:\KluelessPetshop\Handson folder. 

3. Open visual studio code and navigate to the Chart folder created

4. Make sure you install the Helm extension in the visual studio.

    ![(helm-extension.png)](helm-extension.png)

5. Create a file called Chart.yaml (Upper case C, it is important, helm searches for the Chart.yaml). This file will have the charts details about the name version etc. 

6. Copy the code to Chart.yaml from the gist [here](https://gist.github.com/karthikeyanVK/ac1431cb683d0f30f33f597043a5cccb)

7. Create a file called values.yaml, this file will be used to save the value of the variables that we will be using in the templates we create for product and order microservices. Replace the karthik3030 with your docker registry name.

8. Copy the code to values.yaml from the gist [here](https://gist.github.com/karthikeyanVK/d6d166c9b972e816a594673b85d46c7d)

9. Create folder called templates and also add two folders inside templates named orders and products in the templates folder created. 

10. Your folder structure in the visual studio code should look like below. 
    
    ![(folderstructure.png)](folderstructure.png)

11. Navigate to products folder and create a file called deployment.yaml, this files captures the container name and replica count of products api.

12. Copy the code from Gist [here](https://gist.github.com/karthikeyanVK/dde4772d38315b438a51bf9366a44b2b) to deployment.yaml 

13. In the products folder and create a file called service.yaml. This file contains the details to access the pods of products api that is created by deployment.yaml. Service will get you the common IP for the replicaset that is created, which consists of multiple pods.

14. Copy the code from the Gist [here](https://gist.github.com/karthikeyanVK/3d5973d2276042573a97965c92f56a13) to service.yaml file. 

15. Navigate to orders folder and create a file called deployment.yaml, this files captures the container name and replica count of orders api.

16. Copy the code from Gist [here](https://gist.github.com/karthikeyanVK/a76fa121a57a4e540332e18f7cff7da1) to deployment.yaml in the order folder.

17. Navigate to orders folder and create a file called service.yaml. This file contains the details to access the pods of products api that is created by deployment.yaml. Service will get you the common IP for the replicaset that is created, which consists of multiple pods.

18. Copy the code from the Gist [here](https://gist.github.com/karthikeyanVK/1f40985392380ffdf1eaebe5b88578f9) to service.yaml file of orders folder.

19. Add file named ingress.yaml in template folder, this file has the ingress that acts as proxy for the orders and products, here you will give details about how you can navigate to products api(/ navigates to product api) or order api (/orders navigates to order api) based on Url.

20. Copy the code from the Gist [here](https://gist.github.com/karthikeyanVK/759879d12ab8c24b3b2d0f81afec80d3) to ingress.yaml file of template folder. Your folder structure should look like below. 
    
    ![(finalfolderstructure.png)](finalfolderstructure.png)

21. Save all the files. 

## NEXT: [Deploy Product and Orders Microservices in AKS](Deploy-Product-And-Orders-using-helm-In-k8)










