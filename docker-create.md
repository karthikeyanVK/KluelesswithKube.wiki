Once the prerequisites is set, you will create the docker file that is needed for the workshop. You will create Orders and products docker image and upload in docker hub as public repository and use them in our HELM Chart.

1. Go to the folder you cloned KluelessPetshop.

2. Run the below docker command to build the products api. Go to the  PetShop.API folder and run the below command.

    ```docker build -t petshopproducts -f  "PetShop.Products/DockerFile" . ```

3. Test the docker build by running them using the below command.

    ``` docker run -t -p 8080:80 petshopproducts:latest ```
   
4. Run the below docker command to build the orders api. Go to the  PetShop.API folder and run the below command.

    ``` docker build -t petshoporders -f  "PetShop.Orders/DockerFile" . ```  


3. Test the docker build by running them using the below command.

    ``` docker run -t -p 8081:80 petshoporders:latest ```


## Upload the files to Docker Hub

* Open Powershell
* Check docker login authenticates successfully by running the command

```
`docker login`
```

* Open powershell and run the below command to prepare the orders and product images.

```
docker tag petshoporders <your-docker-registry-name>/petshoporders 
docker tag petshopproducts <your-docker-registry-name>/petshopproducts
```

* Push the file to docker hub using the below command.

```
docker push <your-docker-registry-name>/petshoporders 
docker push <your-docker-registry-name>/petshopproducts

5. Make sure you install the Helm extension in the visual studio.

    [![(helm-extension.png)](helm-extension.png)

