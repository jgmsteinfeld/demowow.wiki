## Getting the Latest AMI

1. Login to your AWS account and note the account number.  This is necessary so AMI can be shared with your account.
![AWS Account Number](https://user-images.githubusercontent.com/28930867/133857466-eea67729-2018-4717-b6e6-5dc4df03bf10.png)

2. Send a message to the [demowow Teams Installation Channel](https://teams.microsoft.com/l/channel/19%3aad7c710751664d458c984c6a29a74690%40thread.tacv2/Installation?groupId=c62f9bea-b605-44c2-96df-796502affdaf&tenantId=8bcff170-9979-491e-8683-d8ced0850bad)

     > _**NOTE: Lastest AMI is demowow_v1.6**_

## Launch a new instance based on this AMI

1. Login to your AWS Console
1. Switch to Region:  N. Virginia (US-East-1)
1. Goto AMI’s select Private images

   ![Private Image](https://user-images.githubusercontent.com/28930867/133858706-93b51fc9-cc24-4b30-bcab-16ba9616b91e.png)

1. Select the shared AMI and click the **Launch** button at the top and enter the following information
   * **Step 2: Instance Type = t2.2xlarge** – 8vCPUs, 32 GB RAM – We are working to slim down the requirements, but this is what we recommend for the current version.
   * **Step 3: Configure Instance Details** = \<Click Next\>
   * **Step 4: Add Storage** = \<Click Next\>
   * **Step 5: Add Tags** = \<Add Appropriate Tags like "Owner = \<Your Name\>, Purpose = DemoWow Demos"
   * **Step 6: Configure Security Group** - You need to add zScalar and your true Public IP address entries
     * Goto: https://ip.zscaler.com/
     * Click on "Connection Quality" at the top of the screen

       ![zScalar.com](https://user-images.githubusercontent.com/28930867/133860311-026016e0-29ea-45df-ba31-bdec6b56f381.png)
     * External IP has your original provider IP Address

       ![External IP](https://user-images.githubusercontent.com/28930867/133860415-c5c7e395-5714-4deb-9442-b8a36a45532b.png)
     * Your entries should look similar to the following:
       
       ![Security Group Setup](https://user-images.githubusercontent.com/28930867/133860540-6d09705c-0efc-4737-bd13-6793e07732f8.png)

       > _NOTE: Do not forget to delete the existing open IP as this will make this instance vulnerable to hackers_

       ![Delete Open SSH Entry](https://user-images.githubusercontent.com/28930867/133860634-71b3a9ea-bef8-4df4-bdce-61889c7cfac2.png)

     * Click **"Review and Launch"** 

## Launch Kubernetes Cluster & Application Environment

1. ssh to your AWS instance as ec2-user _(with your SSH Key)_
   
   `$ ssh ec2-user@<your VM public IP> -i <your privatekey.pem>`

2. Validate the files exist in your ec2-user home directory (/home/ec2-user)by running:

   `ls -la`

   > NOTE: You should see the following file in the /home/ec2-user directory:  _install_microservices_demo.sh_

3. Run the installer (sudo or root not required) which will setup the entire Kubernetes (K8s) environment by running: 
   
   `$ ./install_micorservices_demo.sh”` 
   
   and selecting “1” to deploy the Boutique application.

   ![Install_microservices_demo.sh](https://user-images.githubusercontent.com/28930867/133861162-b7a164f2-1967-4bfd-96f6-bc22ebda0f00.png)

   > _**NOTE: This script will take about ~5 min to run and it installs the following:**_
   > * Stands up the Kubernetes cluster using Minikube
   > * Deploys “istio” Service Mesh into the cluster – This is used to visualize the application and can do more things like traffic shaping, induce errors and delays
   > * Deploys “node-exporter” into the cluser – Allows us to get node level metrics
   > * Deploys “Prometheus” monitoring into the cluster – We utilize Prometheus to get metric and event data about the cluster and the Boutique app via ACC-M
   > * Deploys “Grafana” dashboard into the cluster – This is the interface to pull Service Map, Alert, metricbase data into this dashboard to show how “open” our Observability platform is.
   > * Deploys “Boutique” microservices based app into the cluster – This is the main app we use for the environment
   > * Deploys “Chaos-Mesh” into the cluster – We can utilize this for induce issues (Ex. DNS issues, Pod failures, Network Delays, etc..) into the environment.

   
   > _**NOTE: disregard “unable to recognize” and other warning messages. These are expected and are not required for a running environment.**_

4. Details for accessing the environment are in a file called “microservicesaccess”, in your home directory (“/home/ec2-user”). Display the contents of this file by catting it out: 
   
   `$ cat microservicesaccess`

   The output should look similar to the following:
   
   ![microservicesaccess file](https://user-images.githubusercontent.com/28930867/133861953-841e8746-2fda-4011-8733-55addaf0e91d.png)

5. Now click (or copy paste) the links in your “microservicesaccess” to validate the different components are running in your cluster:

   * **Boutique PublicIP Access:** This is the Boutique web application
   * **Boutique Public IstioGateway URL:** This is the IP for the Istio Ingress Gateway which intercepts traffic for Service-Mesh visibility, but will bring you to same Boutique app page

     ![Boutique Home Page](https://user-images.githubusercontent.com/28930867/133867731-dec88adf-ab1d-4420-b042-b2f728cbeee4.png)

   * **Public Kiali Access:** This will bring up the Kiali dashboard that provides a graphical way to view the Istio Service-Mesh information
   * **Public Prometheus URL:**  Prometheus URL – ACC-M will capture metrics/events for K8s and Application
   * **Public Grafana URL:** Grafana Dashboard Interface
   * **Kubernetes Dashboard URL:**  K8s dashboard for visualizing health of K8s environment
     > NOTE: When going to this dashboard you will a page saying "Your Connection is not private". You just need to type the following while on that screen

       `thisisunsafe`

       ![K8 Dashboard Warning Page](https://user-images.githubusercontent.com/28930867/133867835-d7c30baa-bc1d-4e68-987e-0f9f7e234caf.png)
      
   * **Chaos-Mesh Dashboard URL:** Chaos-mesh allows us to introduce random failures into the environment.  No current tests but will be added shortly. In the meantime, please feel free to play and add your own tests (https://chaos-mesh.org/)

## Deploy “Cloud Native Operations” Store Application (Version 2.1.7)






