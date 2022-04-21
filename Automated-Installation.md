## ServiceNow Pre-Requisites

Validate the following Plugins are turned on:

**Base Plugins**
* MetricBase (com.snc.clotho)
* ServiceNow IntegrationHub Enterprise Pack Installer (com.glide.hub.integrations.enterprise) 
    > (Note: You will need to login to your instance as Maint)
* Knowledge Management Advanced Installer (com.snc.knowledge_advanced.installer)
* I18N: Knowledge Management Internationalization Plugin v2 (com.glideapp.knowledge.i18n2)
* Knowledge Management Advanced (snc.knowledge_advanced)

**Store Application Plugins**
* CMDB CI Class Models (sn_cmdb_ci_class) - Version 1.21.0 or higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/ae99d84b2320330006c0110d96bf65b3/1.28.0)
* Discovery and Service Mapping Patterns (sn_itom_pattern) - Version 1.0.72 or higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/06a71b1367e4130051c9027e2685ef1e/1.0.81)
* Agent Client Collector Framework version (sn_agent) - Version 2.7.0 [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/deb59787c317030039a3553a81d3aee9/2.7.0)
* Event Management Core (sn_em_ai) - Version 19.2.8 or higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/b0548dac9f4a0300df729b0cc32e702f/19.2.8?referer=%2Fstore%2Fsearch%3Flistingtype%3Dallintegrations%25253Bancillary_app%25253Bcertified_apps%25253Bcontent%25253Bindustry_solution%25253Boem%25253Butility%25253Btemplate%26q%3Devent%2520management%2520core&sl=sh)
* Agent Client Collector for Monitoring (. ) - Version 3.1.0 or Higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/deb59787c317030039a3553a81d3aee7/3.1.0)
* AWS CloudFormation Spoke (sn_aws_cdfrmtn_spk) - v.1.0.0 or Higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/11b8f096876c1010aec3819b88cb0b41/1.0.0)
* Amazon EC2 Spoke (sn_amazon_ec2_spok) - v1.2.0 or Higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/c408bad20f220010b489c7d92f767e6f/1.2.0)
* **(Rome Release Only)** - Metric Intelligence (sn_metrics_ng) - Version 1.1.3 or higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/bd52fc4f5bafe0100a72d01fb681c77a)
* (Optional) Health Log Analytics ( ) - Version 19.1.5 or higher [(Store Link)](https://store.servicenow.com/sn_appstore_store.do#!/store/application/80fae9692b1c0200c5233f74b4da1524/19.1.5?referer=%2Fstore%2Fsearch%3Flistingtype%3Dallintegrations%25253Bancillary_app%25253Bcertified_apps%25253Bcontent%25253Bindustry_solution%25253Boem%25253Butility%25253Btemplate%26q%3DHealth%2520log&sl=sh)






## Launch a new Amazon Linux 2 instance

1. Login to your AWS Console and goto EC2 and click on **Launch Instances** button and enter the following information
   * **Step 1: Choose an Amazon Machine Image (AMI)** = Make sure to select "Amazon Linux 2 AMI (HVM), SSD Volume Type" AMI
   ![Amazon Linux 2 Instance Type](https://user-images.githubusercontent.com/28930867/134737923-3b7906a6-4962-494a-bb78-5c936879cd7f.png)
   * **Step 2: Instance Type = t2.2xlarge** – 8vCPUs, 32 GB RAM – We are working to slim down the requirements, but this is what we recommend for the current version.
   * **Step 3: Configure Instance Details** = \<Click Next\>
   * **Step 4: Add Storage** = 100GB or Larger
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
   
   ```
   ssh ec2-user@<your VM public IP> -i <your privatekey.pem>
   ```

2. Install demowow pre-requisites by copying the command below in your SSH Session. (Make sure you are in the /home/ec2-user directory). Change "\<demowow ssh password\>" on command below with a password of your choice. Plase make sure this is at least 8 character longs and has upper and lower case characters and contains at least 1 special charcter. 

   ```
   wget -O - https://github.com/jgmsteinfeld/demowow/releases/download/v1.6.4/install_demowow.sh <demowow ssh password> | bash
   ```

2. Validate the files exist in your ec2-user home directory (/home/ec2-user)by running:

   ```
   ls -la
   ```

   > NOTE: You should see the following file in the /home/ec2-user directory:  _install_microservices_demo.sh_

3. Logout and back into your EC2 insance - This is needed so ec2-user's docker permissions can take effect

4. Validate docker permissions are set by running the following command and making sure no errors are displayed

   ```
   docker version
   ```

## (Optional) - Setup connection to LightStep to get tracing data

1. Create a Lightstep Access Token fron your LightStep Instance (If you don't have one already)
2. On the demowow EC2 Instance
	- Edit /home/ec2-user/install_boutiqueapp.sh  - Uncomment line below and insert your LightStep Access Token
      ```
      #Create secret for accessing your LightStep environment
      kubectl -n boutique create secret generic lightstep-credentials --from-literal=accessToken="\<LightStep Access Token>"
      ```
   
   - cd "/home/ec2-user/git/microservices-demo/release"
	   - run "mv kubernetes-manifests.yaml kubernetes-manifests.bak"
	   - run "cp kubernetes-manifests.lightstep kubernetes-manifests.yaml"
   - cd "/home/ec2-user/git/istio-1.11.2/samples/addons"
	   - edit "lightstep_prom_LS_sidecar.yaml" and paste in your LightStep Access Token on the following line:
         ```
         - --destination.header=lightstep-access-token=<LightStep Access Token>
         ```
   - Deploy the sidecar by running the following:
	   - kubectl -n istio-system apply -f ./lightstep_prom_LS_sidecar.yaml

## Install Containerized Applications

1. Run the installer (sudo or root not required) which will setup the entire Kubernetes (K8s) environment by running: 
   
   ```
   ./install_microservices_demo.sh
   ``` 
   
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
   
   ```
   cat microservicesaccess
   ```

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

       <img src="https://user-images.githubusercontent.com/28930867/133867835-d7c30baa-bc1d-4e68-987e-0f9f7e234caf.png" width="600" height="350" />
      
   * **Chaos-Mesh Dashboard URL:** Chaos-mesh allows us to introduce random failures into the environment.  No current tests but will be added shortly. In the meantime, please feel free to play and add your own tests (https://chaos-mesh.org/)

## Deploy “Cloud Native Operations” Store Application (Version 2.1.7 on Quebec & 2.2.4 on Rome)

1. Follow Instructions for Cloud Native Operations for Version your on ([2.1.7 for Quebec](https://store.servicenow.com/sn_appstore_store.do#!/store/application/5d279757b7e960108e2ab96fce11a9a8/2.1.7) & [2.2.4 for Rome](https://store.servicenow.com/sn_appstore_store.do#!/store/application/5d279757b7e960108e2ab96fce11a9a8/2.2.1))

    > **NOTE: CNO Install Guide and update sets are found in the "Supporting Links and Docs" section in the lower right**
      <img src="https://user-images.githubusercontent.com/28930867/135730632-05506737-2666-430b-8438-ac64b01d8f53.png" width="400" height="250" />

2. **IMPORTANT:  Install the update sets referenced above before installing the CNO Application**

    > **NOTE:  If you don’t have HLA on your instance, don’t load the HLA Update Set.**

3. After CNO install, create a ServiceNow User the MID will connect to the instance as. This user needs to have the following role permissions:
   * mid_server
   * discovery_admin
   * app_service_admin
   * evt_mgmt_admin (only if Health Log Analytics is installed on the instance)

4. In our instance go to **Cloud Native Operations > Deploy to K8s Cluster** and click on **Copy to clipboard** under the deploy section
   <img width="1791" alt="Deploy CNO to K8s Cluster" src="https://user-images.githubusercontent.com/28930867/135732062-30697232-db5d-44c0-826c-22b0b6f93fca.png">

5. Go back to your Demowow EC2 instance terminal window and as ec2-user paste the deploy command you just copied.

    > **NOTE: Make sure to use the user you just defined in the previous step when asked. Also, if asked if you are using a Proxy, type n"**

     After you copy and paste the Deploy MID and agents command into your DemoWow check that the “servicenow” namespace exists in the cluster by running:
     
      `$ kubectl get namespace`

      Output should look like the following:

      ![kubectl CNO Ooutput](https://user-images.githubusercontent.com/28930867/135731340-9e51db56-08f4-4af7-b134-bd5ab02d68da.png)
 
      This will automatically do the following:
      * Deploy Containerized MID & ACC-M into the Cluster
      * Discover your Cluster & Resources
         * via Kubernetes discovery (automatic)
         * via reading service relationships via [Istio Service-Mesh](https://istio.io/latest/about/service-mesh/) or [tcpdump](https://www.tcpdump.org/index.html#documentation) (via eBPF connections)
      * Deploy ACC-M checks for health of the cluster & resources

        > **NOTE: It could take a few 10-15 minutes for Cluster to be discovered and checks to be deployed.  Below is a diagram showing the process of what is happening when installing CNO in a cluster.**
          
        <img src="https://user-images.githubusercontent.com/28930867/135731558-af87481a-a18e-46dc-b39b-57eafce36920.png" width="800" height="600" />

6. To validate the install do the following
   * Goto **“Cloud Native > K8s Mid Servers”** and validate the MID installed and validated.
   * After midserver is up goto **“Cloud Native > K8s Agents”** and validate you have 2 Agents (See Below)
     <img width="1503" alt="2021-10-02_17-27-18" src="https://user-images.githubusercontent.com/28930867/135732423-8e6434e4-9e0e-4a0b-936f-0779e5c515f9.png">

   * Next goto **“Discovery > Status”** and after a few minutes you should see a “Kubernetes discover from MID in cluster” schedule discovery. 

7. Goto your “Kubernetes Dashboard” and you can watch progress of what is being discovered. When it is complete your dashboard counts for this one cluster should look similar to the screenshot below.

   <img width="1000" alt="2021-10-02_17-41-53" src="https://user-images.githubusercontent.com/28930867/135732515-08ecff1d-f287-4903-a074-7e3b0cd41aea.png">

8. To validate discovery worked properly check the following:
   * Navigate to **“Cloud Native Admin > Service Mapping Candidates”** and click on **“frontend-external”** and then click on **“Kubernetes Connectivity”** button and validate screen shows all the correct relationships discovered from Istio Service-Mesh. CNO can also get connectivity via the included tcpdump utility, so ServiceMesh is not required (See Below).
     <img width="1200" alt="2021-10-02_17-49-45" src="https://user-images.githubusercontent.com/28930867/135732665-2de4b591-9a4a-4661-8843-8b6c53a4bf20.png">

     This should almost mirror the view you have in the Kiali dashboard. Since they are both reading Service-Mesh connections (Kiali dashboard link is found on the EC2 instance by running: 
      
      ```
      cat /home/ec2-user/microservicesaccess
      ```
       
      And click on copy into your browser the URL for **“Public Kiali Access”**
      > **Note: Cloud Native Operations can get service to service connections via tcp connections as well as Istio Service-Mesh**

      <img width="1200" alt="2021-10-02_17-49-45" src=https://user-images.githubusercontent.com/28930867/135732785-414051d3-c5f9-458f-b6d1-24b24614ced3.png>

9. Create an application service from K8’s Istio Service-Mesh Discovery
   * Goto **“Cloud Native Admin > Service Map Candidates”** and click on **“Frontend-external”** candidate.  This is the main entry point for the Boutique application itself and thus the candidate we want to create a service map for.  
   * Click on the **“Create Application Service”** button as seen below which will create an application service from the discovered Istio Service-Mesh relationships in our cluster.

     <img width="1000" alt="2021-10-02_18-07-33" src="https://user-images.githubusercontent.com/28930867/135732954-51bfcae7-df8d-40c6-9f17-c1e2c212c7a8.png">

   * Your map should look like the following:

     <img width="1200" alt="2021-10-02_18-11-09" src="https://user-images.githubusercontent.com/28930867/135733028-fc7fb082-6fc3-477b-b7a8-6b8232c905d8.png">

   * If you want to change the name of the Application Service now is the time to do so as we need the application service name set prior to configuring HLA to parse the logs.

## Install demoWow update sets

1. Download DemoWow Update sets from the following location:
   * [DemoWow Update Sets](https://servicenow.sharepoint.com/sites/itxamssc/Shared%20Documents/Forms/AllItems.aspx?originalPath=aHR0cHM6Ly9zZXJ2aWNlbm93LnNoYXJlcG9pbnQuY29tLzpmOi9zL2l0eGFtc3NjL0VoVlc5TEI4akxkSW5WRHJvTkxoV1E0QjZsOUpWZ3JrMk9tZ1dMa05yalpxTmc%5FcnRpbWU9RGc3XzBOVVoyRWc&sortField=LinkFilename&isAscending=true&viewid=49082c6f%2D8a44%2D489b%2Da23b%2D62197cf2da59&id=%2Fsites%2Fitxamssc%2FShared%20Documents%2FProject%20ITx%2F%23demoWow%2FDemoWow%20Install)

2. Install the update sets in the following order:
   * DW_01_SN_Slack_Integration_v1.0.0.xml
   * DW_02_Event_Generator_v2.5.xml
   * DW_03_DemoWow_01.xml
   * DW_03_DemoWow_02.xml
   * DW_04_Microservice availability and performance.xml
   * DW_05_System Status v2 1.0.1.xml
   * DW_06_System Status v2_1.xml
   * DW_07_System Status v2 - Global Update.xml
   * DW_08_DemoWow_KB_EvtGen.xml
   * DW_09_Grafana plugin v1.3.xml
   * DW_10_demowow_tag_based_alert_config.xml (May not need)
   * DW_11_CNO_Fix_DiscoPattern_1085.xml (May Not need in v2.4.3 of CNO)
   * DW_12_CNO Disco K8 HLA Fix 121221.xml (May Not need in v2.4.3 of CNO)
   * DW_13_sys_remote_update_set_DEF0267767_missing_key_value_after_k8s_discovery.xml (May Not need in v2.4.3 of CNO)

## Update URL field for the Application Service

   We have some ACC-M checks to measure response time of the Boutique application and microservice components. To make it easier to setup and manage a new “URL” field has been added to the application service and Kubernetes service CI classes. We now need to update these URL fields so our checks work.

1. Go to **“Event Management > Services > Application Services”** and from the list view click on the gear icon and add the **"URL"** field to the list put in the Boutique application URL which is **“Public IstioGateway URL”** from your EC2 instance (See Below).

   <img width="1510" alt="2021-10-03_23-07-18" src="https://user-images.githubusercontent.com/28930867/135787360-91740cf6-3892-4c34-9352-7ead69cbf6ea.png">
   
3. Click **“Update”** and to make sure you have the right URL click on the link and make sure your Boutique application is brought up
   ![image](https://user-images.githubusercontent.com/28930867/135786725-c0b4ffee-4bf3-48f3-bddd-92409c20f273.png)

## Update Agent Check Definitions and Agent Policies

   There is a custom Agent Client Collector policy "Microservice availability and performanc" that will check the health of the Boutique app and microservices.  We need to update this custom policy so they point to the ACC agent in your cluster. We will also update the URL of a couple of your microservices used by these check definitions.

1. Go to **“Agent Client Collector > Policies”** and open the **“Microservice availability and performanc”** policy 
    
    > NOTE: name is truncated due to size of name field

2.	Click on **“Edit in Sandbox”** and go to the **“Proxy Settings”** tab and update this with the ACC agent that has the most checks (See below) and click **“Save”** and then **“Republish”** and **“Publish”** in the dialog that pops up.

    <img width= 1200 src="https://user-images.githubusercontent.com/28930867/136631024-4a5df404-ffaa-47ea-ab4e-798ad20e2360.png">

3. We need to update our Kubernetes microservices with their appropriate URLs. This will allow us to directly monitor their availability and performance.

4.	Go to **“Configuration > Kubernetes > Services” and add “Service URL”** to the list view.

    <img width=1200 src="https://user-images.githubusercontent.com/28930867/136632140-a5b21b0c-7caa-4228-a8f4-20464f27d4d4.png">


5. Update the **cartservice** and **productcatalogservice** URLs to the following values:
   * cartservice **“Service URL” = <Value of the “Public IstioGateway URL”>/cart**
   * productcatalogservice **“Service URL” = <"Public IstioGateway URL">/product/66VCHSJNUP**

    <img width=1200 src="https://user-images.githubusercontent.com/28930867/136632568-bad1f563-f18c-43d8-9418-880078b89406.png">


## Update Metric View Configuration

We now need to update the Metric View Configurations so that Microservice metric charts show up correctly in the Operator Workspace for our microservices.

1. Go to **“Event Management > Administration > Metrics View Configuration”** and filter the list for **“Configuration Item Type = cmdb_ci_kubernetes_service”**. This should give you a list of 4 metric view configurations (see below)

   <img width=1200 src="https://user-images.githubusercontent.com/28930867/136633996-3a65d033-b862-4397-a233-a9c3f06a9255.png">

2. We need to update **“Source Metrics Types”** to point to the right ones.  Here is the mapping that should be done.

   <img width="1200" src="https://user-images.githubusercontent.com/28930867/137816465-09527f30-5aa7-4338-90e4-361126df1d37.png">

## Update IntegrationHub Connection to integrate with your DemoWow EC2 Instance

1.	Go to **“IntegrationHub > Connections”** and click on **“demoWowConn”** connection.
2.	Change the **“Host”** field to the Private IP Address of your EC2 instance & Change the **“MID Server”** to your containerized MID running in the cluster and click **"Update"**.

    <img width=1200 src="https://user-images.githubusercontent.com/28930867/136634311-7adfa759-51e5-414b-be09-935c2f81f754.png">

3.	Go to “Credentials” and click on the **“demowow”** credential and change the following:
    * **“SSH private key”** to private key you used to launch your EC2 instance.  Open the .pem private key file and copy the entire contents to your SSH private key field

    * Select your containerized mid as the specific MID Server to use
    * Save the record.

       <img width=1200 src="https://user-images.githubusercontent.com/28930867/136634430-fe5bc27f-98d4-4b43-af7b-2917e16a7828.png">

       > **NOTE: Make sure you get entire contents even including the Begin and End RSA PRIVATE KEY lines**.


4. Now click “Test Credential” against your demowow EC2 instance and make sure it comes back successful.

## Configure Slack Integration

Follow these steps to setup a slack workspace and receive notifications when alerts and automated DevOps change requests are created.

1.	Go to Slack.com
2.	Click on **"Create a workspace"**

    <img width=1200 src=https://user-images.githubusercontent.com/28930867/136640420-d53b37ab-c887-4265-a757-fdf6143dfd9f.png>


3.	Note that you must create your workspace using your personal email ID as you would not have Slack Admin access within ServiceNow

    <img width=300 src="https://user-images.githubusercontent.com/28930867/136640486-565e7b97-082a-4b6c-9cce-204f2e509bc3.png">
    <img width=300 src="https://user-images.githubusercontent.com/28930867/136640491-d38c7b6a-7872-4f4a-90a7-f5b39f1ac6a0.png">

4.	Note that you will receive a different code in your email

    <img width=300 src=https://user-images.githubusercontent.com/28930867/136640981-c637412c-d882-4406-918d-e850beb47716.png>
    <img width=300 src="https://user-images.githubusercontent.com/28930867/136640982-ca41f4b3-afb0-4898-9baf-f395f0384151.png">

5.	You can give any name for your company and project
6.	Skip the step about **"adding teammates"** and open slack as shown below

    <img width=600 src="https://user-images.githubusercontent.com/28930867/136641299-c4862dc4-81da-4837-9952-ff7c1910a3fb.png">

7. A new workspace will be available for you

    <img width=600 src="https://user-images.githubusercontent.com/28930867/136641365-b3126d5e-8597-41f8-8b2e-ff2154a0db20.png">

8. Create a channel and give it a meaningful name like SREops


   <img width=250 src="https://user-images.githubusercontent.com/28930867/136641442-c2875826-994d-4afa-9278-44dbedc710ef.png">
   <img width=300 src="https://user-images.githubusercontent.com/28930867/136641454-081a36ba-ce94-42f9-9b0a-4805bde05c35.png">

9. Go to **"Manage Apps"** as shown below

   <img width=400 src="https://user-images.githubusercontent.com/28930867/136641622-0ce787c2-c3f6-4cda-b0f8-114ab023e726.png">

10. Search for webhooks and click on **"incoming webhooks"** as shown below
    <img width=800 src="https://user-images.githubusercontent.com/28930867/136641677-3a6f42e9-a6ac-4518-82dc-fb1f08916e55.png">

11. From the subsequent page that loads, click on **"Add to Slack"** as shown below

12. Now choose the channel you created in a previous step

    <img width=800 src="https://user-images.githubusercontent.com/28930867/136641798-366d41fb-0a3c-4a5c-82ab-5d089760fa16.png">

13. A webhook URL will be generated. Copy that as we will be adding that to the ServiceNow instance

    <img width=1200 src="https://user-images.githubusercontent.com/28930867/136641873-f13bf0b3-94d8-4a51-afd3-3f12d57ad0a3.png"> 

14. In your ServiceNow instance go to **“SN Slack Integration > Configuration”** and paste in your Webhook URL from the step above and make sure the **“Enable Slack Integration”** is set to true

    <img width=400 src="https://user-images.githubusercontent.com/28930867/136641925-6f9d2ad7-47a2-47f8-a75b-32d8adcc0738.png">


