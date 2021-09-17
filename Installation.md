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







