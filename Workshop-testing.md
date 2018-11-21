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
#### Challenge:
**<Question>**

{{%expand "Expand here to see the solution" %}}
<Solution>
{{% /expand %}}
```
| Tutorial Name | Testing owner | Testing owner2  | Added challenge Q & A | Critical error | Everything works  👍🏽 🤡|
|---|---|---|---|---|---|
| Helm (https://eksworkshop.com/helm_root/) | Vijay  | Trevor  | 👍🏽 from Trevor |   | 👍🏽 from Trevor 👍🏽 from Vijay |
| Network Policies (https://eksworkshop.com/calico/) | Theo | Trevor | 👍🏽 from Brent & Peter |   | 👍🏽 from Trevor 🤡 from Theo (pending [#159](https://github.com/aws-samples/eks-workshop/pull/159)) |
| Statefulsets (https://eksworkshop.com/statefulset/) | Geremy | Nikita | 👍🏽 from Nikita |   | 👍🏽 from Nikita 🤡 from Geremy  |
| Service Mesh (https://eksworkshop.com/servicemesh/) | Geremy  | Carmen |   | https://github.com/aws-samples/eks-workshop/issues/151 (please verify and suggest solution), and minor stuff here https://github.com/aws-samples/eks-workshop/pull/153  | 👍🏽 from Carmen 🤡 from Geremy pending issue and PR  |
| Batch (https://eksworkshop.com/batch/) | Brian | Nikita |   |   | 👍🏽 from Nikita  |
| Tracing with X-Ray (https://eksworkshop.com/x-ray) | Brian | Shawn |  |   | 👍🏽 from Shawn  |
| Healthchecks (https://eksworkshop.com/healthchecks/) | Carmen | Shawn |  👍🏽 from Shawn & Vijay |   | 👍🏽 from Carmen  👍🏽 from Shawn (PR submitted)|
| Introduction (https://eksworkshop.com/introduction/) |  Geremy |   |   |   |🤡 from Geremy  |
| Prerequisites (https://eksworkshop.com/prerequisites/) | Jai | Geremy  |   |   | 👍🏽 from Jai 🤡 from Geremy |
| Launch EKS (https://eksworkshop.com/eksctl/) | Prabhat | Brian |   |   |   |
| Kubernetes Dashboard (https://eksworkshop.com/dashboard/) | Prabhat | Brian |   |   |   |
| Deploy Microservices (https://eksworkshop.com/deploy/) | Jai |   |   |   | 👍🏽 from Jai |
| Logging (https://eksworkshop.com/logging/) | Vijay | Brent |   | Vijay - issue with cwl streaming to es  | 👍🏽 from Brent  |
| CI/CD (https://eksworkshop.com/codepipeline/) | Vijay |   | PR submitted  |   |  Vijay - pending issue and PR |
| AutoScaling (https://eksworkshop.com/scaling/) |   |   |   |   |   |
| Monitoring (https://eksworkshop.com/monitoring/) | Jai | Peter | 👍🏽 from Peter  |   | 👍🏽 from Jai 👍🏽 from Peter |
| Cleanup (https://eksworkshop.com/cleanup/) |   |   |   |   |   |
| Conclusion (https://eksworkshop.com/conclusion/) |   |   |   |   |   |
|  |   |   |   |   |   |


