# Phase 3 - Workload

> In this phase, we are introducing the sample workload and pushing the changes to GitHub so GitHub Actions can build and push the container image to Amazon ECR. We will simply use the `main` branch here, though you are free to use your own branch, if preferred. Now, that ECR image becomes the baseline workload for the upcoming phases and simulates following behaviors:

> - **API Gateway / Frontend:** Accepts HTTP requests and generates mock transactions or metrics.
> - **Background Worker:** Processes internal queue tasks and runs lightweight CPU loops for testing autoscaling later.
> - **Configurable / Metrics Endpoint:** Exposes a Prometheus `/metrics` endpoint for Grafana scraping in Phase 4.

Make sure that your terminal is in the correct directory: `/portable-k8s-cluster/terraform/aws/phase-3-workload/`

- **Pre-requisites**
    **Reminder:** If you used a region other than `us-west-2`, update the region wherever applicable in your workflow, manifests, and CLI commands.

  - **1.** In the AWS Console, create an IAM user with programmatic access keys ([AWS Documentation](https://repost.aws/knowledge-center/create-access-key)) and attach the **AmazonEC2ContainerRegistryFullAccess** policy. Save the Access Key ID and Secret Access Key securely.
  
  - **2.** In GitHub, open your repository and go to **Settings > Secrets and variables > Actions**. Click **New repository secret** and add:
  ```text
  AWS_ACCESS_KEY_ID
  AWS_SECRET_ACCESS_KEY
  ```
    
  - **3.**: From your Visual Studio code or IDE, make sure it is connected and authenticated to your GitHub repository. Refer to this documentation ([Visual Studio Code - Source Control](https://code.visualstudio.com/docs/sourcecontrol/github)).

  - **4.**: While in `/portable-k8s-cluster/terraform/aws/phase-3-workload/`:
  - **A.** Under the `manifests/` folder, open the file **02-deployment.yaml** and replace `<AWS_ACCOUNT_ID>` on line 20 with your AWS Account ID, and update `us-west-2` if you used a different region.
  - **B.** Stage, commit, and push your changes so the pre-configured workflow in `.github/workflows/` runs (adjust the path if you are running from a different working directory):
    ```bash
    git add /portable-k8s-cluster/terraform/aws/phase-1-foundation/
    git add /portable-k8s-cluster/terraform/aws/phase-2-security/
    git add /portable-k8s-cluster/terraform/aws/phase-3-workload/
    git add /portable-k8s-cluster/.github/workflows/
    git commit -m "ci: Add phase 1~3 and introduce our first pipeline"
    git push origin main
    ```
    
    - **5.**: Check the **Actions** tab in GitHub to confirm the workflow succeeds, and verify in the AWS Console that the image appears in your ECR repository.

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
        (Once confirmed, you can cancel the port-forwarding from your CLI by CTRL+C).
