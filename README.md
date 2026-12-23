# terraform-was-ecs-cluster
### Usage 

#### Please paste below code 

module "ecs-cluster" {
  source            = "Nikan2016/ecs-cluster/aws"
  name              = "cluster_name"
  containerInsights = "enabled"
}



#### please run the following commands 
````
terraform init
terraform apply -auto-approve
````