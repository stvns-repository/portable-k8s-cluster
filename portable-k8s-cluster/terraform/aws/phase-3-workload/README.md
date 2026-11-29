# Phase 3 - Workload

> At this phase, we will now introduce the workload and push the changes via GitHub. This will require us to configure GitHub actions and authenticate using AWS Credentials. The goal is to push the image to AWS ECR, and that image will be the baseline
configuration for the next phase of our lab.

Make sure that your terminal is in the correct directory: `/portable-k8s-cluster/terraform/aws/phase-3-workload/`

- **Pre-requisites**
    **As a reminder, if you initially used a different region, make sure to change it on both items 1 and 2.**

  - **1.**: From the AWS console, create a new IAM User with access keys ([AWS Documentation](https://repost.aws/knowledge-center/create-access-key). Then assign the AWS Managed policy **AmazonEC2ContainerRegistryFullAccess**.
    Save the Acess Key and Secret Access Key in a safe place.
  
  - **2.**: Now, on the GitHub UI interface; Select your repositry, then go to Settings, select **Secrets and variables**, then select Actions. Click **New repository secret**. Create the following secrets and fill them with the keys you've created from
  the previous step:
    ```
    AWS_ACCESS_KEY_ID
    AWS_SECRET_ACCESS_KEY   
     ```
    
  - **3.**: From your Visual Studio code or IDE, make sure its connected and authenticated to your GitHub repository.
  Refer to this documentation ([Visual Studio Code - Source Control) https://code.visualstudio.com/docs/sourcecontrol/github]).

  - **4.**: At this point, you should still be on `/portable-k8s-cluster/terraform/aws/phase-3-workload/`. Make sure to follow the steps below:
    - A. Under `manifests` folder, replace **<AWS_ACCOUNT_ID>** on line 20 with your own AWS Account ID. If you used a different region, then simply replace `us-west-2` with the appropriate region code.
    - B. Run the following as we need to push all the files to git (the .github/workflows are pre-populated already upon cloning this repository):
         ```
         git add /portable-k8s-cluster/terraform/aws/phase-1-foundation/
         git add /portable-k8s-cluster/terraform/aws/phase-2-security/
         git add /portable-k8s-cluster/terraform/aws/phase-3-workload/
         git add /portable-k8s-cluster/.github/workflows/
         git commit -m "ci: Add phase 1~3 and introduce our first pipeline"
         git push origin main
         ```
    
    - **5.**: Once the pipeline is done running, you can confirm if its successful from the GitHub Actions, then check the worklflow. You can also validate if an image is pushed to the ECR repository from your AWS Account. 

    - **6.**: Lastly, we'll now pull the image from ECR and apply the manifest files via kubectl:
        ```
        aws eks update-kubeconfig --region us-west-2 --name portable-k8s-cluster
        kubectl apply -f manifests/
        ```
        > Once the deployment is created, you can now test to see if you can access it locally. 
         ```
         kubectl port-forward svc/sre-simulator-svc -n workload-app 8000:80
        ```
        Open your browser and validate if you see any outputs from this URL: http://localhost:8000/metrics
        (Once confirmed, you can cancel the port-forwarding from your CLI by CTRL+C)
