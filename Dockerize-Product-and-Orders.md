Once the prerequisites is set, you will create the docker file that is needed for the workshop. You will create Orders and products docker image and upload in docker hub as public repository and use them in our HELM Chart.

1. Open the visual studio code (if not already opened) and navigate to the folder you cloned KluelessPetshop, in pre-requisites.

2. Run the below docker command to build the products api. Go to the  PetShop.API folder and run the below command.

    ``` docker build -t petshopproducts -f  "PetShop.Products/DockerFile" . ```

3. Run the docker build by running them using the below command.

    ``` docker run -t -p 8080:80 petshopproducts:latest ```

4. Test http://localhost:8080/api/getproducts using postman as below and you should see the results

    [![(productpostmantest.png)](productpostmantest.png)
   
5. Run the below docker command to build the orders api. Go to the  PetShop.API folder and run the below command.

    ``` docker build -t petshoporders -f  "PetShop.Orders/DockerFile" . ```  

6. Test the docker build by running them using the below command.

    ``` docker run -t -p 8081:80 petshoporders:latest ```

7. Test the POST of http://localhost:8081/api/saveorders using postman use the below JSON in body.
   
    ```{
                "OrderId":"37EDCACA-C902-431A-B935-A1FCF05CA52A",
                "CustomerId":"17EDCACA-C902-431A-B935-A1FCF05CA52A",
                "ProductId":"37EDCACA-C902-431A-B935-A1FCF05CA52A",
                "Quantity":"3"
        }```

8. You should see the results.
    [![(postmanorders.png)](postmanorders.png)


## Upload the files to Docker Hub

* Create an account in docker hub if you dont have one already(https://hub.docker.com/signup), otherise you can skip this step
* Open Powershell
* Check docker login authenticates successfully by running the command

```
`docker login`
```

* Open powershell and run the below command to prepare the orders and product images(replace your docker registry name).

```
docker tag petshoporders <your-docker-registry-name>/petshoporders 
docker tag petshopproducts <your-docker-registry-name>/petshopproducts
```

* Push the file to docker hub using the below command.

```
docker push <your-docker-registry-name>/petshoporders 
docker push <your-docker-registry-name>/petshopproducts
```

## Install Helm Extension

Make sure you install the Helm extension in the visual studio.

    [![(helm-extension.png)](helm-extension.png)

