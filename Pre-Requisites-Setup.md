Please install the following before starting the workshop

1. Install DOCKER. Open Powershell, make sure to linux containers and Run the ``` docker run hello-world ``` command and you should see the below output.

    [![N|Solid](Hello-docker.png)](Hello-docker.png)

2. Make sure you have installed Visual studio code in your system. You can download @  https://code.visualstudio.com/download

3. Create a folder in d: and name it as Kluelesspetshop in powershell, Clone the source code with below command. 
``` git clone https://github.com/karthikeyanVK/KluelessPetshop.git ```

4. Navigate to Kluelesspetshop folder and open the folder Kluelesspetshop in visual studio code

5. Create Azure kubernetes service(AKS), using the below steps. Please login into azure using https://portal.azure.com

6. Search for AKS in the search panel. 
[![N|Solid](akscreate.png)](akscreate.png)

7. Click add button and select 'Add Kubernetes cluster'
[![N|Solid](add.png)](add.png)

8. Enter a unique and select resource group, make sure you select 'node size' as b2ms for the node size.
[![N|Solid](createcluster.png)](createcluster.png)

9. Click on Review + Create to create AKS. Your configuration changes will be validated and then you need to click on 'Create' again to get AKS created.

10. Install Helm in your system. You can download the Helm 3, https://github.com/helm/helm/releases/tag/v3.3.1

11. Once this done you are good to go for the handson. 