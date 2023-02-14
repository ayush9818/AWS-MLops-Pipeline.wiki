### **Parameters Description of endpoint_config:**
> * region : region of operation of the pipeline . For eg : ap-northeast-1
> * iam_role : Sagemaker Execution Role ARN or custom created role ARN 
> * bucket_name : name of the s3 bucket used in the pipeline
> * model_dir : relative s3 directory where model artifact (.tar.gz file) is stored
> * model_path : name of the .tar.gz file or model artifact
> * container_uri : inference container image s3 URI 
> * endpoint_name : name of the inference endpoint to be created
> * model_name : name of the sagemaker model to be created . Can keep same as endpoint_name 
> * config_name : endpoint configuration name. Can keep same as endpoint_name
> * instance_count : number of instances to be used for inference 
> * instance_type : type of machine to be used for inference
> * model_uri : Complete s3 path of the model artifact or .tar.gz file

---

### **Parameters Description of inference_config:**
> * region : region of operation of the pipeline . For eg : ap-northeast-1
> * endpoint_name : name of the inference endpoint to be invoked
> * payload_path : relative s3 path of the input image 