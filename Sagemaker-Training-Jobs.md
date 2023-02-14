### **Parameters Description for Job Config** :

> * bucket_name : name of the s3 bucket which is used in the pipeline
> * aws_role : Sagemaker Execution role ARN or custom created Role ARN
> * ecr_image_uri : Training Image ECR URI
> * instance_count : number of instances to be used in model training
> * instance_type : GPU or CPU machine type to be used. For eg. ml.m4.xlarge, ml.p3.2xlarge
> * data_dir : local directory where config.json is present which is to be used as training config for model training. [Link](https://github.com/ayush9818/AWS-MLops-Pipeline/blob/main/data/config.json)
> * base_job_name : name of the training job
> * job_dir : relative s3 directory where all the jobs needed to be created

### **Parameters Description for Train Config** :

