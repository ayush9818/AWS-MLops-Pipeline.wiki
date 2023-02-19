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

## Files Description

* inference_resources.py : This file is used to create and delete inference resources. It can perform following operations : 
  * Create model, endpoint configurations and endpoints for on providing action = create_endpoint and following endpoint types :  

      * real-time-endpoint
      * multi-model-endpoint
      * serverless-endpoint
  * Delete model, endpoint configurations and endpoints upon providing action = delete_endpoint

* invoke_endpoint.py : This script is used to invoke the above mentioned endpoints

* inference/model_handler.py : This is the master inference script. This script loads the model in the memory one time on initalization. Whenever inference requests come, handle method is called which performs following actions : 
  * download the input image 
  * invokes the model with the given input 
  * Perform any post processing operation like formatting the yolov8 raw predictions and return back the output

* inference/dockerd_entrypoint.py : Entrypoint file of the Docker Container. This file is called when sagemaker runs the command docker run <image_name> serve . This is in turn call the model_handler.py 