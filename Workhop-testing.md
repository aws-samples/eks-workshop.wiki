Date: 11-20-18

All the testing will be done on Master branch (https://eksworkshop.com/)

Things to watch:
1) NodePort - highlight to open Security Group, also provide info about Network limitation because most standard WIFI blocks ephemeral ports (1024-65535). Suggest to use phone tethering
Add notice script here:
```text
{{% notice tip %}}
NodePort leverages the network configuration of the Worker Node. You will need to ensure that you have added the relevant network ports to the Security group assigned to the Worker node in [EC2 Instances](https://console.aws.amazon.com/ec2).

If you have trouble connecting to the Public IP:Port of the worker, then the traffic may be blocked by a VPN/Firewall/Wifi Network Policy. You may try from a cell phone or tethered connection.
{{% /notice %}}
```
2) File linking, upload files to repo rather than using personal repos. See here: https://eksworkshop.com/logging/deploy/

3) Challenge Q & A
Challenge Example: 
```text
{{%expand "Expand here to see the solution" %}}

kubectl proxy --port=8080 --address='0.0.0.0' --disable-filter=true &
This will start the proxy, listen on port 8080, listen on all interfaces, and will disable the filtering of non-localhost requests.

This command will continue to run in the background of the current terminal's session.

{{% notice warning %}} We are disabling request filtering, a security feature that guards against XSRF attacks. This isn't recommended for a production environment, but is useful for our dev environment. {{% /notice %}}

{{% /expand %}}
```
| Tutorial Name | Testing owner | Testing owner2  | Added challenge Q & A | Critical error | Everything works  👍🏽 🤡|
|---|---|---|---|---|---|
| Helm (https://eksworkshop.com/helm_root/) | Vijay  | Trevor  |   |   | 👍🏽 from Trevor 👍🏽 from Vijay |
| Network Policies (https://eksworkshop.com/calico/) | Theo | Trevor |   |   | 👍🏽 from Trevor  |
| Statefulsets (https://eksworkshop.com/statefulset/) | Geremy | Nikita |   |   | 👍🏽 from Nikita  |
| Service Mesh (https://eksworkshop.com/servicemesh/) | Geremy  | Carmen |   |   | 👍🏽 from Carmen  |
| Batch (https://eksworkshop.com/batch/) | Brian | Nikita |   |   |   |
| Tracing with X-Ray (https://eksworkshop.com/x-ray) | Brian | Shawn |   |   |   |
| Healthchecks (https://eksworkshop.com/healthchecks/) | Carmen | Shawn |   |   | 👍🏽 from Carmen  |
| Introduction (https://eksworkshop.com/introduction/) |  Geremy |   |   |   |🤡 from Geremy  |
| Prerequisites (https://eksworkshop.com/prerequisites/) | Jai | Geremy  |   |   | 👍🏽 from Jai 🤡 from Geremy |
| Launch EKS (https://eksworkshop.com/eksctl/) | Prabhat | Brian |   |   |   |
| Kubernetes Dashboard (https://eksworkshop.com/dashboard/) | Prabhat | Brian |   |   |   |
| Deploy Microservices (https://eksworkshop.com/deploy/) | Jai |   |   |   | 👍🏽 from Jai |
| Logging (https://eksworkshop.com/logging/) | Vijay |   |   |   |   |
| CI/CD (https://eksworkshop.com/codepipeline/) | Vijay |   |   |   |   |
| AutoScaling (https://eksworkshop.com/scaling/) |   |   |   |   |   |
| Monitoring (https://eksworkshop.com/monitoring/) | Jai | Peter | 2 |   | 👍🏽 from Jai 👍🏽 from Peter |
| Cleanup (https://eksworkshop.com/cleanup/) |   |   |   |   |   |
| Conclusion (https://eksworkshop.com/conclusion/) |   |   |   |   |   |
|  |   |   |   |   |   |



